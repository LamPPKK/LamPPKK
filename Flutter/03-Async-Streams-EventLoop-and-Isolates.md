# 3. Async, Streams, Event Loop & Isolates

## 3.1. Dart Concurrency Model: Event Loop, Microtask Queue & Event Queue

Every Dart **Isolate** runs on a **single thread** powered by an **Event Loop** with two FIFO queues:

1. **Synchronous code** executes immediately to completion on the main call stack.
2. **Microtask Queue** (high priority): Drained **completely** after synchronous execution and after every event-queue item before moving on (`scheduleMicrotask`, `Future.microtask`, synchronous `Future.value(...).then(...)`).
3. **Event Queue** (normal priority): Handles external/async events one by one — I/O, `Timer`, user gestures, `Future(() => ...)`, and `Stream` events.

```dart
import 'dart:async';

void main() {
  print('1. Sync start');
  Future(() => print('4. Event Queue'));
  scheduleMicrotask(() => print('3. Microtask Queue'));
  print('2. Sync end');
}
// Output: 1 -> 2 -> 3 -> 4
```

---

## 3.2. `async`, `async*`, `await`, and `.then()`

| Keyword / Method | Role & Behavior |
| :--- | :--- |
| **`async`** | Marks a function as asynchronous; automatically wraps its return value in a `Future<T>`. |
| **`async*`** | Marks an asynchronous generator function returning a `Stream<T>`, emitting values over time via `yield` or `yield*`. |
| **`await`** | Pauses execution of the **current `async` function only**, yielding control back to the Event Loop so the UI stays responsive, and resumes when the `Future` resolves. Makes async code read sequentially; handle errors with `try / catch`. |
| **`.then()`** | Registers a callback to run once the `Future` completes **without** pausing the statements immediately below it. Handle errors with `.catchError()` or `onError`. |

> **Intuitive Analogy (`await` vs. `.then()`):**
> - **`await`:** *"I promise to give you a cake if I finish baking it — stand right here and wait until I hand it to you before doing anything else in this routine."*
> - **`.then()`:** *"I promise to give you a cake when I finish baking it, and I'll call you to pick it up in `.then()`. Meanwhile, go ahead and run the rest of your tasks."*

```dart
Future<String> fetchProfile() async {
  try {
    final data = await Future.delayed(const Duration(seconds: 1), () => 'Lam');
    return data;
  } catch (e) {
    return 'Guest';
  }
}

void loadWithoutWaiting() {
  fetchProfile().then((name) => print('Loaded: $name'));
  print('Runs immediately before fetchProfile completes');
}
```

---

## 3.3. `Future` vs. `Stream`

| Aspect | `Future<T>` (`async`) | `Stream<T>` (`async*` / `StreamController`) |
| :--- | :--- | :--- |
| **Definition** | An **object representing the eventual result** of a single asynchronous operation. | An **asynchronous sequence of events/data** delivered over time. |
| **Emission Count** | Completes **once** with either a single value or an error. | Emits **zero, one, or many** values and/or errors until closed. |
| **Producer Syntax** | `async` + `return value` | `async*` + `yield value` / `yield* otherStream` |
| **Consumer Syntax** | `await future` or `future.then(...)` | `await for (final item in stream)` or `stream.listen(...)` |
| **Typical Use Cases** | HTTP `GET`/`POST`, reading a file once, local DB single query. | WebSocket messages, Firebase real-time snapshots, sensor events, BLoC state streams. |

> **Common Interview Corrections & Clarifications:**
> - A `Future` is **not** "an asynchronous function" itself — it is the **result placeholder object** returned by an `async` function (or `Future` constructor).

---

## 3.4. Stream Types & Transformations

- **Single-Subscription Stream:**
  - Allows only **one listener** during its entire lifetime (calling `.listen()` a second time throws `StateError: Stream has already been listened to`).
  - Buffers events until subscribed; ideal for finite data like HTTP responses or file I/O.
- **Broadcast Stream:**
  - Allows **multiple concurrent listeners** (`Stream.asBroadcastStream()` or `StreamController.broadcast()`).
  - Events emitted while a listener is not subscribed are dropped; ideal for UI events and shared state streams.
- **Transformations (`.transform()` / `StreamTransformer`):**
  - Processes, filters, debounces, or maps incoming stream events before forwarding them downstream (alongside built-in operators like `.map()`, `.where()`, `.asyncMap()`).

> **Important Correction — Streams Are NOT Multithreaded:**
> Saying *"a broadcast stream has multiple threads"* is a common misconception. A Broadcast Stream supports **multiple listeners/subscriptions** running on the **same single Isolate thread**, not parallel OS threads.

---

## 3.5. True Parallelism with `Isolate`

Because Dart's Event Loop runs on a single thread per Isolate, heavy CPU-bound computation (large JSON decoding, image/video encoding, cryptography) can block UI frames (`> 16.6 ms`) even when wrapped in `async`/`Future`.

- **What is an `Isolate`?** An independent worker with its **own memory heap and Event Loop**. Isolates share **no mutable state**, eliminating locks and race conditions, and communicate solely via message passing (`SendPort` / `ReceivePort`).
- **Modern `Isolate.run` (Dart 2.19+ / Dart 3+):** Simplifies one-off background computation (replacing Flutter's older `compute()` helper for pure Dart code):

```dart
import 'dart:convert';
import 'dart:isolate';

Future<Map<String, dynamic>> parseLargeJson(String rawJson) async {
  return Isolate.run(() => jsonDecode(rawJson) as Map<String, dynamic>);
}
```

---

[‹ Previous: 2. Dart OOP & Java Comparison](./02-Dart-OOP-and-Java-Comparison.md) | [← Back to My Flutter Handbook](./My%20Flutter%20Handbook.md) | [Next: 4. Flutter Widgets, Lifecycle & Trees ›](./04-Flutter-Widgets-Lifecycle-and-Trees.md)
