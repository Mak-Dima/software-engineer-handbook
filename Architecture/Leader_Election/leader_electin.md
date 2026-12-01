# Leader election

Is the consensus process by which a distributed cluster of nodes deterministically selects a single node as the primary coordinator to serialize state mutations, manage shared resources, and execute singleton tasks without conflicting writes.

### Why It Matters
- Prevents split-brain corruption: Without a single source of truth, concurrent nodes accepting conflicting writes diverge in state, causing silent data loss or corrupted invariants.
- Eliminates per-operation distributed locking: Instead of running expensive multi-node consensus on every task, nodes elect one leader via quorum once and let it coordinate locally until failure.
- Automates high-availability failover: When a primary database replica, message broker partition leader, or job scheduler crashes, automated election restores write availability within seconds without human intervention.
- Guarantees singleton execution: Cron schedulers, compaction workers, and cluster controllers require exactly one active instance at any instant to avoid duplicate side effects.

### Under the Hood
Modern production systems implement leader election using consensus algorithms such as Raft or Paxos, or via lease-backed coordination services (etcd, ZooKeeper) built on top of them.
1.Maintain steady-state authority via heartbeats:Interval typically 50–150 ms.The active leader periodically broadcasts empty AppendEntry heartbeat messages to all followers (follower 1, follower 2). Each valid heartbeat carries the leader's current term (a monotonically increasing logical clock) and resets every follower's local election countdown timer.
2.Detect leader failure via randomized election timeout:Window typically 150–300 ms.If the leader crashes or suffers a network partition, heartbeats stop arriving. Each follower runs a randomized election timer; the first node whose timer expires assumes the leader is dead and initiates a new election. Randomization prevents all followers from timing out simultaneously.
3.Increment term and transition to candidate:The timed-out follower increments its local term counter by 1, transitions its role from follower to candidate, votes for itself, and resets its election timer.
4.Solicit quorum votes via RequestVote RPCs:The candidate broadcasts RequestVote messages containing its new term and log completeness metadata (last log index and term) to all peers. A peer grants a Yes vote only if the candidate's term is at least as high as its own, it has not yet voted in that term, and the candidate's log is at least as up-to-date as the voter's.
5.Establish leadership upon reaching majority quorum:Once the candidate collects votes from a strict majority of nodes ($\lfloor N/2 \rfloor + 1$, e.g., 2 of 3 nodes), it transitions to become leader. It immediately sends AppendEntry heartbeats to assert authority, suppress competing elections, and acquire a fencing token for external mutations.
6.Resolve split votes or stale leaders:If multiple candidates split the vote and no node achieves a majority before the election timer expires, candidates increment their term again and start a new round. If a partitioned former leader reconnects with a lower term, it immediately steps down to follower upon seeing any message with a higher term.

```go
import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	clientv3 "go.etcd.io/etcd/client/v3"
	"go.etcd.io/etcd/client/v3/concurrency"
)

func runLeaderLoop(ctx context.Context, endpoints []string, nodeID string) error {
	cli, err := clientv3.New(clientv3.Config{
		Endpoints:   endpoints,
		DialTimeout: 5 * time.Second,
	})
	if err != nil {
		return fmt.Errorf("connect etcd: %w", err)
	}
	defer cli.Close()

	// Create a 10-second TTL session; etcd automatically refreshes keep-alives
	// in the background until this process dies or loses network connectivity.
	session, err := concurrency.NewSession(cli, concurrency.WithTTL(10))
	if err != nil {
		return fmt.Errorf("create lease session: %w", err)
	}
	defer session.Close()

	election := concurrency.NewElection(session, "/cluster/scheduler/leader")

	log.Printf("[%s] Campaigning for leadership...", nodeID)
	// Blocks until this node wins the election or ctx is canceled.
	if err := election.Campaign(ctx, nodeID); err != nil {
		return fmt.Errorf("campaign failed: %w", err)
	}

	// Retrieve the election key's ModRevision to serve as a fencing token.
	leaderResp, err := election.Leader(ctx)
	if err != nil {
		return fmt.Errorf("fetch leader metadata: %w", err)
	}
	fencingToken := leaderResp.Kvs[0].ModRevision
	log.Printf("[%s] Elected leader with fencing token=%d", nodeID, fencingToken)

	// Execute leader-only work while lease remains valid.
	ticker := time.NewTicker(2 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			resignCtx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
			defer cancel()
			_ = election.Resign(resignCtx)
			return nil
		case <-session.Done():
			// Lost lease (e.g., network partition or GC pause); immediately halt leader duties.
			return fmt.Errorf("[%s] lost leadership lease", nodeID)
		case <-ticker.C:
			// Pass fencingToken to downstream storage so stale leaders are rejected.
			log.Printf("[%s] Executing coordinated task (token=%d)", nodeID, fencingToken)
		}
	}
}

func main() {
	nodeID, _ := os.Hostname()
	if err := runLeaderLoop(context.Background(), []string{"localhost:2379"}, nodeID); err != nil {
		log.Fatal(err)
	}
}
``` 

### Trade-offs and Pitfalls
Architecture Trade-offsMechanismExamplesProsConsExternal Coordination Serviceetcd, ZooKeeper, ConsulBattle-tested consensus; decouples cluster state from app logicExtra infrastructure hop; operational overhead to maintain quorum clusterEmbedded Consensus LibraryHashiCorp Raft, etcd/raftZero external dependencies; lowest network latencyComplex state-machine integration; application nodes must have odd-numbered static membershipDatabase Lease / Advisory LockPostgreSQL pg_try_advisory_lock, DynamoDB conditional writesUses existing datastore; simple to deploySingle-database SPOF unless backed by consensus; clock-skew sensitivity on TTL columnsCritical PitfallsZombie leaders from GC pauses or clock drift: A leader may freeze during a stop-the-world garbage collection pause, lose its lease, and resume writing after a new leader has been elected. Local timers cannot prevent this; downstream storage must enforce fencing tokens by rejecting any request carrying a token lower than the highest seen token.Write throughput bottleneck: Routing every mutation through one leader caps cluster write throughput at a single machine's CPU and NIC capacity. Scale by partitioning data into shards and running an independent leader election per shard.Leadership flapping: Setting heartbeat intervals or lease TTLs too aggressively causes transient network jitter to trigger false elections, halting cluster progress while nodes repeatedly re-elect.Even-numbered clusters: Running 2 or 4 nodes provides no fault tolerance gain over 1 or 3 nodes because majority quorum ($\lfloor N/2 \rfloor + 1$) still requires 2 or 3 surviving nodes respectively, while increasing split-vote probability. Always deploy odd-numbered quorums (3, 5, or 7).

![](./Leader%20Election.jpeg)

### Question:"How do you ensure only one worker processes a critical job or manages shard state at a time in a distributed system, and how do you prevent two nodes from acting as leader simultaneously?"60-Second 
### Answer:
"I use consensus-backed leader election, typically via a coordination service like etcd or ZooKeeper, or an embedded Raft group. Nodes compete to acquire an ephemeral lease tied to a heartbeat session. Under the hood, nodes use monotonically increasing term numbers and majority quorum voting—requiring $\lfloor N/2 \rfloor + 1$ votes—so two nodes cannot win the same term.The active leader sends periodic heartbeats to renew its lease and reset followers' randomized election timers. If the leader crashes, a follower's timer expires first, it increments the term, wins a quorum, and takes over.The biggest edge case is split-brain caused by a long GC pause or asymmetric network partition, where an old leader wakes up thinking it still holds the lease. To guarantee safety, I pair leader election with fencing tokens—passing the lease's monotonically increasing revision number on every downstream write so storage rejects stale requests from deposed leaders."