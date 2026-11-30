# Navigation 3 
Navigation 3 is a Compose-first navigation library in which the application owns and mutates the back stack directly as snapshot state (SnapshotStateList), while NavDisplay resolves keys into lifecycle-scoped NavEntry instances and arranges them into single- or multi-pane Scene layouts.

### Why It Matters
- Eliminates dual-state synchronization bugs: Navigation 2 encapsulated the back stack inside NavController, forcing application state to mirror controller state and causing race conditions or IllegalStateException crashes on rapid clicks. Nav3 makes your SnapshotStateList the single source of truth—pushing is add(), and popping is removeLastOrNull().
- Decouples navigation state from layout (Scene): A single back stack renders one screen on compact phones or two side-by-side panes (such as list-detail) on tablets and foldables via SceneStrategy, without nested NavHost hierarchies.
- Composable, opt-in entry scoping: NavEntryDecorator chains attach rememberSaveable state and ViewModelStore lifecycles per entry rather than coupling everything to monolithic Fragment-era NavBackStackEntry objects.
- Type-safe destinations by default: Destinations are plain Kotlin objects or data classes carrying typed fields directly, eliminating string route templates and URI argument parsing.

### Under the Hood
- Typed Keys (NavKey): Every destination is modeled as an immutable key object (typically @Serializable implementing NavKey). Route arguments live directly as typed properties on the key.
- Snapshot-Backed Stack (NavBackStack): rememberNavBackStack(...) creates a SnapshotStateList<NavKey> backed by rememberSerializable so stack contents survive configuration changes and process death. Because it is Compose snapshot state, any list mutation automatically triggers recomposition in observers.
- Key-to-Entry Resolution (entryProvider): NavDisplay observes the back stack and passes each key to entryProvider: (T) -> NavEntry<T>. The entryProvider { entry<KeyType> { ... } } DSL maps each key type to a NavEntry<T> pairing the key, metadata map, and @Composable content lambda.
- Decorator Pipeline (NavEntryDecorator): Before rendering, NavDisplay wraps each NavEntry through entryDecorators in order:SaveableStateHolderNavEntryDecorator binds a SaveableStateHolder slot to the entry key so rememberSaveable persists while the entry sits beneath the top of the stack and is disposed in onPop.ViewModelStoreNavEntryDecorator provisions a dedicated ViewModelStoreOwner per entry and clears its ViewModelStore when the entry is popped.
- Layout Calculation (SceneStrategy and Scene): NavDisplay passes the decorated NavEntry list to a SceneStrategy (defaulting to SinglePaneSceneStrategy). The strategy inspects entry metadata and window dimensions to return a Scene defining which entries render simultaneously (entries) and which remain underneath (previousEntries).
- Transition and Predictive Back Execution (NavDisplay): NavDisplay feeds the active Scene into AnimatedContent using transitionSpec and popTransitionSpec, while integrating system predictive back gestures (predictivePopTransitionSpec) that invoke your onBack callback upon completion.

```Kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.lifecycle.viewmodel.navigation3.rememberViewModelStoreNavEntryDecorator
import androidx.navigation3.runtime.NavKey
import androidx.navigation3.runtime.entry
import androidx.navigation3.runtime.entryProvider
import androidx.navigation3.runtime.rememberNavBackStack
import androidx.navigation3.runtime.rememberSaveableStateHolderNavEntryDecorator
import androidx.navigation3.ui.NavDisplay
import kotlinx.serialization.Serializable

@Serializable
data object Home : NavKey

@Serializable
data class ProductDetail(val id: String) : NavKey

@Composable
fun AppNavigation() {
    val backStack = rememberNavBackStack(Home)

    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),
            rememberViewModelStoreNavEntryDecorator()
        ),
        entryProvider = entryProvider {
            entry<Home> {
                Button(onClick = { backStack.add(ProductDetail(id = "42")) }) {
                    Text("Open Product 42")
                }
            }
            entry<ProductDetail> { key ->
                Column {
                    Text("Product ID: ${key.id}")
                    Button(onClick = { backStack.removeLastOrNull() }) {
                        Text("Back")
                    }
                }
            }
        }
    )
}
```

![](./Navigation3.jpeg)

### Trade-offs & Pitfalls
- Uncontrolled stack mutations: Because the back stack is plain mutable state, calling backStack.add() directly inside composition causes infinite recomposition loops, and unguarded click handlers can push duplicate screens on rapid double-taps unless checked (if (backStack.lastOrNull() != target)).
- Key equality and identity bugs: SaveableStateHolder and ViewModelStore rely on key equality to track entry lifetimes. Keys must implement stable equals and hashCode (data object or data class); using mutable properties or standard classes breaks state retention across recompositions.
- Serialization constraints for process death: rememberNavBackStack requires every NavKey to be @Serializable. Passing non-serializable objects (callbacks, bitmaps, complex domain models) inside keys fails persistence—pass primitive IDs instead and resolve data inside a scoped ViewModel.
- Manual deep-link synthesis: Unlike Navigation 2's declarative URI matching in NavGraph, Nav3 leaves incoming Intent URI parsing and initial back stack construction to your application layer.
- Adaptive layout setup overhead: Multi-pane rendering requires configuring a SceneStrategy (such as ListDetailSceneStrategy) and attaching layout metadata to entry<T> definitions rather than working out of the box with default single-pane settings.

### Question: 
"How does Jetpack Compose Navigation 3 differ from Navigation 2, and how does it work under the hood?"60-Second       
Answer:     
"The core shift in Navigation 3 is back stack ownership. In Navigation 2, NavController encapsulated the back stack internally, which meant your UI state had to stay synchronized with an opaque controller and adapt to Fragment-era abstractions. In Navigation 3, your application owns the back stack directly as a Compose SnapshotStateList—typically via rememberNavBackStack. Pushing a destination is just backStack.add(key), and popping is backStack.removeLastOrNull().Under the hood, NavDisplay observes that snapshot list. Whenever the stack changes, NavDisplay maps each typed NavKey to a NavEntry using an entryProvider, wraps those entries in NavEntryDecorators to scope rememberSaveable state and per-entry ViewModelStores, and passes them to a SceneStrategy. The SceneStrategy decides whether to render one entry on a phone or multiple entries side-by-side on a tablet, and NavDisplay animates the resulting Scene with built-in predictive back support."