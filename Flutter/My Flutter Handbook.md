# My Flutter Handbook

> A comprehensive, standardized Flutter & Dart interview preparation handbook covering Dart Core, Sound Null Safety, Dart 3+ OOP & Java Comparisons, Asynchronous Programming (`Future`, `Stream`, Event Loop, `Isolate`), Flutter Widget Trees & Lifecycles, State Management (`BLoC`/`Cubit`), Declarative Navigation, Networking, Native Integration, Testing, Store Publishing, and Performance Profiling — synthesized and corrected from real Flutter technical interview notes.

---

## Table of Contents

### Part I: Core Dart & OOP Foundations

- **[1. Dart Core & Sound Null Safety](./01-Dart-Core-and-Null-Safety.md)**
  - 1.1. Dart Compilation: JIT vs. AOT (and Why Flutter Combines Both)
  - 1.2. Variables & Constants (`var`, `dynamic`, `final`, `const`)
  - 1.3. Sound Null Safety (`?`, `?.`, `!`, `??`, `??=`, `late`, `late final`)
- **[2. Dart OOP & Java Comparison](./02-Dart-OOP-and-Java-Comparison.md)**
  - 2.1. The Four Pillars of OOP in Dart
  - 2.2. `abstract class`, Implicit Interfaces & Dart 3 Class Modifiers
  - 2.3. Mixins (`mixin`, `mixin class`, `with`, `mixin on`)
  - 2.4. Constructors in Dart (Default, Named, `const`, Redirecting, `factory`)
  - 2.5. Java vs. Dart OOP Comparison (`Abstract Class` vs. `Interface`)
- **[3. Async, Streams, Event Loop & Isolates](./03-Async-Streams-EventLoop-and-Isolates.md)**
  - 3.1. Dart Concurrency Model: Event Loop, Microtask Queue & Event Queue
  - 3.2. `async`, `async*`, `await`, and `.then()`
  - 3.3. `Future` vs. `Stream`
  - 3.4. Stream Types (`Single-Subscription` vs. `Broadcast`) & Transformations
  - 3.5. True Parallelism with `Isolate`

### Part II: Flutter Framework, Architecture & Production

- **[4. Flutter Widgets, Lifecycle & Trees](./04-Flutter-Widgets-Lifecycle-and-Trees.md)**
  - 4.1. `StatelessWidget` vs. `StatefulWidget` & Core Widgets
  - 4.2. `StatefulWidget` Lifecycle
  - 4.3. Flutter's Three Trees (`Widget`, `Element`, `RenderObject`)
  - 4.4. Keys in Flutter (`ValueKey`, `ObjectKey`, `UniqueKey`, `PageStorageKey`, `GlobalKey`)
  - 4.5. Custom Animations & Custom Painting (`CustomPaint` / `CustomPainter`)
- **[5. State Management & Navigation](./05-State-Management-and-Navigation.md)**
  - 5.1. Purpose of State Management (Ephemeral vs. App State)
  - 5.2. BLoC vs. Cubit
  - 5.3. `flutter_bloc` Core Widgets & `BlocConsumer`
  - 5.4. Navigation: Navigator 1.0 vs. Navigator 2.0 (`Router` & `go_router`)
- **[6. Networking, Native Integration, Testing & Profiling](./06-Networking-Native-Testing-and-Profiling.md)**
  - 6.1. Networking (`http` vs. `dio`) & Backend Communication
  - 6.2. Native Permissions & Wrapping Native Libraries (`MethodChannel`, `Pigeon`, `dart:ffi`)
  - 6.3. Testing Strategies (Unit, Widget, Integration + TDD, BDD, A/B Testing)
  - 6.4. Package Management (`pubspec.yaml` / `pubspec.lock`) & Store Publishing
  - 6.5. Performance Profiling & Optimization (DevTools, UI/Raster Threads)

### Part III: Practical UI Exercise

- **Screen Cloning Challenge:** Pick an existing production app on your phone, randomly choose at least **2 screens**, and recreate their layout, responsive behavior, scrolling, and interactions in Flutter.

---

## Original Reference Links

- [StatelessWidget vs. StatefulWidget (Viblo)](https://viblo.asia/p/statefulwidget-va-statelesswidget-trong-flutter-bWrZn6aQZxw)
- [Flutter Lifecycle & Key Notes (Viblo)](https://viblo.asia/p/flutter-doi-dieu-can-ghi-nho-RQqKLN6zl7z)
- [Flutter Widgets Catalog (GitBook)](https://flutteropen.gitbook.io/flutter-widgets/)
- [Keys in Flutter (Viblo)](https://viblo.asia/p/hoc-flutter-tu-co-ban-den-nang-cao-phan-6-key-la-gi-co-mo-khoa-trai-tim-nang-duoc-khong-ORNZqk4q50n)
