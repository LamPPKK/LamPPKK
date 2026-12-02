# 5. State Management & Navigation

## 5.1. Purpose of State Management

Flutter distinguishes between two kinds of state:
- **Ephemeral (Local) State:** Confined to a single widget (e.g., current tab index, password visibility toggle, animation progress). Best handled with `StatefulWidget` + `setState()`.
- **App (Shared) State:** Shared across multiple screens or retained across user sessions (e.g., auth session, shopping cart, fetched API feeds).

**Why use dedicated State Management?**
1. **Separation of Concerns:** Keeps business logic, networking, and validation out of UI widgets.
2. **Eliminates Prop Drilling:** Avoids passing callbacks and data through deep intermediate widget constructors.
3. **Scoped, Efficient Rebuilds:** Rebuilds only the widgets listening to the changed slice of state.
4. **Predictability & Testability:** Pure state transitions can be unit-tested independently without rendering UI.

---

## 5.2. BLoC vs. Cubit

Both **Cubit** and **Bloc** belong to the `bloc` package and emit streams of immutable states, but differ in how transitions are triggered:

| Feature | `Cubit` | `Bloc` |
| :--- | :--- | :--- |
| **Input Mechanism** | Exposes plain **functions/methods** (e.g., `cubit.increment()`). | Receives **Event objects** via `bloc.add(IncrementPressed())`. |
| **Boilerplate** | Minimal — only defines `State` and methods calling `emit(newState)`. | Higher — requires `Event` classes, `State` classes, and `on<Event>(...)` handlers. |
| **Traceability** | Knows state changes (`onChange`: currentState -> nextState), not which user intent triggered it. | Full audit trail (`onTransition`: currentState + **event** -> nextState). |
| **Event Transformations** | Manual handling required. | Built-in `EventTransformer` (`bloc_concurrency`: `droppable`, `restartable`, `sequential`, debounce/throttle). |
| **Best Used For** | Simple to medium features, forms, counters, straightforward CRUD screens. | Complex flows, search-as-you-type debouncing, multi-source event coordination, strict analytics logging. |

---

## 5.3. `flutter_bloc` Core Widgets & `BlocConsumer`

| Widget | Responsibility |
| :--- | :--- |
| **`BlocProvider`** | Creates and provides a `Bloc`/`Cubit` down the widget subtree via `BuildContext` and automatically closes it on dispose. |
| **`BlocBuilder`** | Rebuilds UI in response to new states (pure widget return; **never** navigate or show snackbars inside `builder`). Supports `buildWhen`. |
| **`BlocListener`** | Executes **one-time side effects** per state change (navigation, `SnackBar`, `showDialog`) without rebuilding UI. Supports `listenWhen`. |
| **`BlocConsumer`** | Combines **`BlocListener` + `BlocBuilder`** into a single widget to avoid deep nesting when a screen needs both UI rebuilds and side effects. |
| **`BlocSelector`** | Filters state updates and only rebuilds when a specific derived property changes. |

```dart
BlocConsumer<AuthBloc, AuthState>(
  listenWhen: (previous, current) => current is AuthFailure || current is AuthSuccess,
  listener: (context, state) {
    if (state is AuthFailure) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.message)),
      );
    } else if (state is AuthSuccess) {
      Navigator.of(context).pushReplacementNamed('/home');
    }
  },
  buildWhen: (previous, current) => previous.runtimeType != current.runtimeType,
  builder: (context, state) {
    if (state is AuthLoading) {
      return const Center(child: CircularProgressIndicator());
    }
    return const LoginForm();
  },
)
```

---

## 5.4. Navigation: Navigator 1.0 vs. Navigator 2.0

| Aspect | Navigator 1.0 (Imperative) | Navigator 2.0 / `Router` API (Declarative) |
| :--- | :--- | :--- |
| **Mental Model** | Imperative stack manipulation: `Navigator.push()`, `pop()`, `pushReplacement()`. | Declarative `List<Page>` bound directly to **application state**. |
| **Architecture** | Single `Navigator` widget managing route overlays. | `Router` coordinated by `RouteInformationParser` (URL <-> config) and `RouterDelegate` (builds `Navigator(pages: [...])` & handles system pop). |
| **Strengths** | Simple, fast to write for linear mobile flows and modal dialogs. | Full browser URL sync (Flutter Web), complex deep linking, auth guards, and multi-tab nested navigation stacks. |
| **Production Practice** | Still great for local dialogs/bottom sheets (`showModalBottomSheet`). | Rarely written raw due to boilerplate; production apps typically adopt **`go_router`** (official wrapper over `Router`). |

> **How Navigator 2.0 Works in One Sentence:**  
> Whenever app state or the incoming OS/browser URL changes, `RouteInformationParser` parses it into a typed route state and `RouterDelegate` declaratively emits an updated `List<Page>` to `Navigator`, letting Flutter diff and animate the route stack automatically.

---

[‹ Previous: 4. Flutter Widgets, Lifecycle & Trees](./04-Flutter-Widgets-Lifecycle-and-Trees.md) | [← Back to My Flutter Handbook](./My%20Flutter%20Handbook.md) | [Next: 6. Networking, Native Integration, Testing & Profiling ›](./06-Networking-Native-Testing-and-Profiling.md)
