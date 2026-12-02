# 1. Dart Core & Sound Null Safety

## 1.1. Dart Compilation: JIT vs. AOT (and Why Flutter Combines Both)

Dart is uniquely positioned for cross-platform UI development because it supports both **Just-In-Time (JIT)** and **Ahead-Of-Time (AOT)** compilation within the same language toolchain.

| Compilation Mode | Used In | How It Works | Key Benefits |
| :--- | :--- | :--- | :--- |
| **JIT (Just-In-Time)** | Debug mode (`flutter run`) | Compiles Dart bytecode incrementally at runtime on the Dart VM while the app is running. | Enables sub-second **Stateful Hot Reload**, fast edit-run cycles, rich debugging, and observatory/DevTools inspection. |
| **AOT (Ahead-Of-Time)** | Profile & Release builds (`flutter build`) | Compiles Dart directly into native ARM64/x86_64 machine code before packaging. | Fast cold startup, predictable **60/120 fps** frame pacing (no runtime compilation jank), smaller runtime footprint, and dead-code tree shaking. |

> **Why Combine Both?**  
> During development, JIT prioritizes **developer velocity** (Hot Reload preserves app state across code edits). In production, AOT prioritizes **runtime performance and predictability** without requiring a JIT compiler or interpreter on the user's device.

---

## 1.2. Variables & Constants (`var`, `dynamic`, `final`, `const`)

| Keyword | Type Resolution | Reassignable? | Deeply Immutable? | Key Characteristics & Flutter Usage |
| :--- | :--- | :---: | :---: | :--- |
| **`var`** | **Static (compile-time)** inferred from initializer | Yes | No | Once inferred (e.g., `var x = 10;` -> `int`), type cannot change. Uninitialized `var x;` defaults to `dynamic`. |
| **`dynamic`** | **Dynamic (runtime)** | Yes | No | Disables static type checking; type can change across assignments. Useful for raw JSON maps, risky if overused. |
| **`final`** | Static (inferred or explicit) | **No** (runtime single-assignment) | **No** (reference only) | Value is computed once at runtime. The reference cannot change, though internal elements of a `final List` can still be mutated. |
| **`const`** | Static (inferred or explicit) | **No** (compile-time constant) | **Yes** (deeply immutable) | Known at compile time and **canonicalized** (identical `const` instances share one memory allocation). Crucial in Flutter to skip unnecessary widget rebuilds. |

```dart
var count = 1;            // Inferred as int; count = 'a' fails at compile time
dynamic payload = 'ok';   // Valid; payload = 42 is also valid at runtime

final now = DateTime.now();         // Runtime constant (valid)
final items = [1, 2];
items.add(3);                       // Valid: reference is final, list contents are mutable

const maxRetries = 3;               // Compile-time constant
const fixedList = [1, 2];
// fixedList.add(3);                // Throws UnsupportedError at runtime
// const badNow = DateTime.now();   // Compile error: not a compile-time constant
```

---

## 1.3. Sound Null Safety

Dart's **Sound Null Safety** makes types **non-nullable by default**. A variable of type `String` can never hold `null`, shifting null-reference bugs from runtime crashes to compile-time errors and allowing the AOT compiler to emit smaller, faster machine code (skipping redundant null checks).

| Syntax / Keyword | Name | Behavior & When to Use |
| :--- | :--- | :--- |
| **`T?`** | Nullable type | Explicitly allows a variable of type `T` to hold `null` (e.g., `String? name`). |
| **`?.`** | Null-aware access | Evaluates member/method only if receiver is non-null; otherwise returns `null` without throwing (`user?.name`). |
| **`!`** | Null assertion operator | Casts `T?` to `T` at your own risk (`user!.name`). **Throws a runtime `TypeError`** if the value is actually `null`. |
| **`??`** | If-null operator | Provides a fallback value if the left-hand expression is `null` (`name ?? 'Guest'`). |
| **`??=`** | Null-aware assignment | Assigns a value **only if** the variable is currently `null` (`cache ??= fetch()`). |
| **`late`** | Deferred / lazy non-nullable | Promises the compiler a non-nullable variable will be initialized before first read. Reads before assignment throw `LateInitializationError`. If initialized inline, evaluates **lazily** on first access. |
| **`late final`** | Deferred single-assignment | Combines `late` with `final`: can be assigned once after declaration (e.g., in `initState()`), then becomes immutable. |

```dart
String? nickname;
print(nickname?.length);            // null (safe, no exception)
final display = nickname ?? 'Anon'; // 'Anon'
nickname ??= 'Lam';                 // Assigned because nickname was null
print(nickname!.toUpperCase());     // 'LAM' (use '!' only when non-null is guaranteed)

late final String apiToken;         // Initialized later (e.g., in initState), only once
```

> **Common Interview Corrections & Clarifications:**
> - **`!.` is not a single operator:** It is the null assertion operator (`!`) followed by member access (`.`). Avoid chaining `!` over external/API data; prefer `??` or local variable promotion (`if (user != null) { ... }`).
> - **`final` vs. `const` on classes:** An instance field in a class can be `final`, whereas a `const` field inside a class must be `static const`. Marking a widget constructor `const` lets Flutter reuse identical widget instances across parent rebuilds.

---

[← Back to My Flutter Handbook](./My%20Flutter%20Handbook.md) | [Next: 2. Dart OOP & Java Comparison ›](./02-Dart-OOP-and-Java-Comparison.md)
