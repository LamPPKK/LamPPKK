# 4. Flutter Widgets, Lifecycle & Trees

## 4.1. `StatelessWidget` vs. `StatefulWidget` & Core Widgets

In Flutter, **everything is a widget** — an immutable configuration description for part of the UI.

| Dimension | `StatelessWidget` | `StatefulWidget` |
| :--- | :--- | :--- |
| **Mutability** | Immutable; depends solely on constructor arguments and inherited context. | Widget class is immutable, but pairs with a mutable **`State<T>`** object that survives rebuilds. |
| **Rebuild Triggers** | Rebuilt only when its parent rebuilds with new configuration or an `InheritedWidget` it depends on changes. | All `StatelessWidget` triggers **plus** internal `setState(() { ... })` calls. |
| **Use Cases** | Static labels, icons, cards, pure presentation components. | Forms, animations, timers, scroll/text controllers, local interactive toggles. |

### Essential Flutter Widget Taxonomy

- **Layout:** `Container`, `Padding`, `SizedBox`, `Row`, `Column`, `Stack`, `Positioned`, `Expanded`, `Flexible`, `Wrap`, `LayoutBuilder`.
- **Scrolling & Lists:** `SingleChildScrollView`, `ListView.builder`, `GridView.builder`, `CustomScrollView` with Slivers (`SliverAppBar`, `SliverList`).
- **Design & Interaction:** `Scaffold`, `AppBar`, `GestureDetector`, `InkWell`, `ElevatedButton`, `TextField`, `FutureBuilder`, `StreamBuilder`.

---

## 4.2. `StatefulWidget` Lifecycle

When a `StatefulWidget` enters the tree, updates, and leaves, its `State` object progresses through a well-defined lifecycle:

| Order | Lifecycle Method | When Called & Best Practices |
| :---: | :--- | :--- |
| **1** | `createState()` | Called once when Flutter inserts the `StatefulWidget` into the tree to create its `State` instance. |
| **2** | `initState()` | Called **once** when `State` is inserted. Initialize controllers, listeners, or one-time async triggers. **Do not** call `Theme.of(context)` / `MediaQuery.of(context)` here (`InheritedWidget` dependencies are not ready yet). |
| **3** | `didChangeDependencies()` | Called immediately after `initState()` and whenever an `InheritedWidget` (`Theme`, `MediaQuery`, `Provider`) referenced by `context` changes. Safe place for `context`-dependent setup. |
| **4** | `build(BuildContext)` | Called after `didChangeDependencies()`, after `didUpdateWidget()`, and after `setState()`. Must remain **pure and fast** (no side effects or API calls). |
| **5** | `didUpdateWidget(oldWidget)` | Called when the parent rebuilds and supplies a new widget configuration of the same `runtimeType` and `key`. Compare `widget` vs. `oldWidget` to update controllers. |
| **6** | `setState()` | Triggered explicitly by your code to mark the `Element` dirty and schedule a `build()`. Always check **`if (!mounted) return;`** after an `await` before calling `setState()`. |
| **7** | `deactivate()` | Called when the `State` is temporarily removed from the tree (may be reinserted in the same frame, e.g., via `GlobalKey`). |
| **8** | `dispose()` | Called **permanently** when the `State` is removed forever. Cancel `Timer`s, close `StreamSubscription`s, and `dispose()` `AnimationController` / `TextEditingController` here to prevent memory leaks. |

---

## 4.3. Flutter's Three Trees (`Widget`, `Element`, `RenderObject`)

Flutter achieves high performance without recreating native views on every rebuild by separating configuration, lifecycle management, and rendering into **three distinct trees**:

| Tree | Role | Mutability & Cost | Lifecycle |
| :--- | :--- | :--- | :--- |
| **Widget Tree** | Lightweight, **immutable** blueprint describing desired UI configuration. | Immutable, very cheap to allocate & discard on every `build()`. | Recreated frequently during rebuilds. |
| **Element Tree** | The **bridge/glue** connecting `Widget` and `RenderObject`; manages widget lifecycle, `BuildContext`, and `State`. | Mutable; **reused** across rebuilds whenever possible. | Created by `createElement()`. Updated in place if `Widget.canUpdate(oldWidget, newWidget)` returns `true`. |
| **RenderObject Tree** | Handles **constraints, layout, hit-testing, and painting** onto the canvas/Skia/Impeller. | Mutable, **expensive** to create and lay out. | Managed by `RenderObjectElement`; only relayouts/repaints when properties actually change. |

> **How Reconciliation Works:** `Widget.canUpdate(oldWidget, newWidget)` checks `oldWidget.runtimeType == newWidget.runtimeType && oldWidget.key == newWidget.key`. If `true`, Flutter updates the existing `Element` with the new widget instead of tearing down and rebuilding the `RenderObject`.

---

## 4.4. Keys in Flutter

Because `Element` matching relies on `runtimeType` and `key`, **Keys** are essential when adding, removing, or reordering sibling widgets of the **same `runtimeType`** that hold state (such as `StatefulWidget` list items). Without a key, Flutter matches elements by index position, causing state to attach to the wrong item.

| Key Type | Scope & Identity | Typical Use Case |
| :--- | :--- | :--- |
| **`ValueKey<T>`** | Equality based on a primitive/value (`ValueKey(item.id)`). | Reordering or deleting items in a list with unique IDs. |
| **`ObjectKey`** | Equality based on object identity (`identical` / `==`). | List items backed by model objects with no single primitive ID. |
| **`UniqueKey`** | Guaranteed unique on every instantiation. | Forcing a widget and its `State` to reset/recreate completely (never create inline inside `build()` unless intentional reset is desired). |
| **`PageStorageKey`** | Persists scroll position or expansion state across tab switches. | Keeping `ListView` scroll offset intact inside a `TabBarView` or `BottomNavigationBar`. |
| **`GlobalKey`** | Unique across the entire app; gives access to `State`, `BuildContext`, and `RenderBox`. | Form validation (`GlobalKey<FormState>`), programmatic widget measurement, or reparenting a stateful widget across trees. **Use sparingly** due to global registry and lookup overhead. |

---

## 4.5. Custom Animations & Custom Painting

### Implicit vs. Explicit Animations
- **Implicit Animations (`AnimatedContainer`, `AnimatedOpacity`, `TweenAnimationBuilder`):** Flutter manages the controller internally; simply change a target property inside `setState()` and Flutter interpolates smoothly.
- **Explicit Animations:** Gives full playback control (`forward`, `reverse`, `repeat`, `stop`) using:
  1. `AnimationController` (driven by a `Ticker` via `SingleTickerProviderStateMixin`, disposed in `dispose()`).
  2. `CurvedAnimation` (non-linear easing like `Curves.easeOutCubic`) + `Tween<T>` (start-to-end range).
  3. `AnimatedBuilder` (rebuilds only the animated subtree, keeping child widgets out of unnecessary rebuilds).
- **`Hero` Widget:** Automatically animates a shared element smoothly across route transitions.

### Custom Painting (`CustomPaint` & `CustomPainter`)
For bespoke charts, signatures, or vector graphics beyond standard widgets, wrap a `CustomPaint` widget with a `CustomPainter`:
- `paint(Canvas canvas, Size size)`: Draw paths, arcs, gradients, and shapes directly onto the `Canvas`.
- `shouldRepaint(covariant CustomPainter oldDelegate)`: Return `true` only when visual properties actually changed to avoid redundant GPU work.

---

[‹ Previous: 3. Async, Streams, Event Loop & Isolates](./03-Async-Streams-EventLoop-and-Isolates.md) | [← Back to My Flutter Handbook](./My%20Flutter%20Handbook.md) | [Next: 5. State Management & Navigation ›](./05-State-Management-and-Navigation.md)
