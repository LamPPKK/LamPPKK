# 2. Dart OOP & Java Comparison

## 2.1. The Four Pillars of OOP in Dart

Like Java, Dart is a pure class-based object-oriented language where every value (even numbers and functions) is an object inheriting from `Object`.

| Pillar | How Dart Implements It | Key Caveats & Notes |
| :--- | :--- | :--- |
| **Encapsulation & Information Hiding** | Library-level privacy via a leading underscore (`_field`, `_method`), paired with `get` / `set` accessors. | Dart has **no** `public`, `private`, or `protected` keywords. Members starting with `_` are private to the **library** (`.dart` file), not strictly to the class. |
| **Inheritance** | Single inheritance via `extends` (`class Dog extends Animal`). | Subclasses inherit non-private fields/methods and call superclass constructors via `super(...)`. Dart does **not** support multiple class inheritance. |
| **Polymorphism** | Subtype overriding using the `@override` annotation and implementing shared interfaces. | `@override` is an **annotation** (not a keyword). Dart does **not** support method overloading (same method name with different parameter signatures). |
| **Abstraction** | `abstract class`, implicit interfaces, and Dart 3+ `abstract interface class` / `sealed class`. | Hides implementation details behind contracts while sharing partial implementations where needed. |

---

## 2.2. `abstract class`, Implicit Interfaces & Dart 3 Class Modifiers

- **`abstract class`:** Cannot be instantiated directly. Can hold `final` or mutable fields, `static` or instance members, and both **abstract methods** (no body) and **concrete methods** (with default implementation).
- **Implicit Interfaces (`implements`):** Every Dart class implicitly defines an interface containing all of its public instance members. Any class can `implements` one or more classes, forcing it to override every member without inheriting implementation.

> **Common Interview Corrections & Clarifications (Dart 3+ Update):**
> - **Legacy Dart 2 myth:** *"Dart has no `interface` keyword."*
> - **Dart 3.0+ reality:** Dart 3 introduced explicit **class modifiers** to control how types are extended or implemented outside their library:
>   - `interface class` / `abstract interface class`: Allows `implements`, **forbids `extends`** outside the defining library (closest equivalent to a Java `interface`).
>   - `base class`: Allows `extends`, forbids `implements` outside the library.
>   - `final class`: Forbids both `extends` and `implements` outside the library.
>   - `sealed class`: Exhaustive closed hierarchy (implicitly abstract) enabling compiler-checked `switch` expressions.

---

## 2.3. Mixins (`mixin`, `mixin class`, `with`, `mixin on`)

A **mixin** provides a clean way to reuse methods and properties across multiple unrelated class hierarchies without using inheritance.

- Declared with the `mixin` keyword (cannot declare generative constructors and cannot be instantiated directly).
- Applied via `with` (`class Duck extends Bird with Swimmer, Flyer`) or implemented via `implements`.
- Cannot be subclassed with `extends`.
- Use **`mixin M on SuperClass`** to restrict which classes may apply the mixin, allowing `M` to safely call members of `SuperClass` (common in Flutter, e.g., `SingleTickerProviderStateMixin on State<T>`).

> **Dart 3+ Rule for `mixin class`:** In Dart 2, any class without a constructor could be used with `with`. Starting in **Dart 3.0**, plain `class` declarations can no longer be mixed in — a type must be explicitly declared as `mixin` or `mixin class`.

```dart
abstract class Performer {
  void perform();
}

mixin Musical on Performer {
  void playInstrument() => print('Playing music...');
}

class Guitarist extends Performer with Musical {
  @override
  void perform() => playInstrument();
}
```

---

## 2.4. Constructors in Dart

| Constructor Type | Syntax Example | Purpose |
| :--- | :--- | :--- |
| **Default (Generative)** | `User(this.name);` | Standard constructor (automatically generated with zero args if none is declared). |
| **Named** | `User.guest() : name = 'Guest';` | Clarifies intent when a class needs multiple initialization paths (substitutes for constructor overloading). |
| **`const` Constructor** | `const Point(this.x, this.y);` | Creates canonicalized compile-time constants when all fields are `final`. Essential for Flutter widget performance. |
| **Redirecting** | `Point.origin() : this(0, 0);` | Delegates initialization to another constructor in the same class. |
| **`factory` Constructor** | `factory A.fromCache() { ... }` | Constructor modifier (not a return type) that executes custom logic and returns an existing cached instance or a subtype. |

```dart
// 1. Factory constructor returning a subtype
class Shape {
  Shape._();

  factory Shape.circle() {
    return Circle._();
  }
}

class Circle extends Shape {
  Circle._() : super._();
}

// 2. Factory constructor returning a cached Singleton instance
class AppCache {
  static AppCache? _instance;
  AppCache._();

  factory AppCache.instance() {
    return _instance ??= AppCache._();
  }
}
```

---

## 2.5. Java vs. Dart OOP Comparison (`Abstract Class` vs. `Interface`)

| Dimension | Java `abstract class` | Java `interface` | Dart Equivalent |
| :--- | :--- | :--- | :--- |
| **Methods** | Abstract & non-abstract methods | Abstract, `default` (Java 8+), `static` (Java 8+), `private` (Java 9+) | `abstract class` (mixed); `abstract interface class` (pure contract) |
| **Variables** | `final` / non-`final`, `static` / non-`static` | Implicitly `public static final` constants | Instance or `static` fields (`final` or mutable) |
| **Inheritance** | Single `extends` only | `extends` multiple interfaces | Single `extends` + multiple `implements` + multiple `with` mixins |
| **Accessibility** | `public`, `protected`, package-private, `private` | `public` by default (`private` helpers in Java 9+) | Library-private (`_name`) or public (`name`) |
| **Design Intent** | **`IS-A` relationship** (e.g., `Car` is a `Vehicle`) sharing base state and guidance | **`CAN-DO` / `LIKE-A` capability** (e.g., `Car` is `Drivable`) across unrelated types | `extends` for `IS-A`, `implements` for contracts, `mixin` (`with`) for shared capabilities |

> **Common Interview Corrections & Clarifications:**
> - In Java 8+, a class implementing an interface is **not** forced to override `default` or `static` methods — only unimplemented `abstract` methods (unless the implementing class itself is `abstract`).

---

[‹ Previous: 1. Dart Core & Sound Null Safety](./01-Dart-Core-and-Null-Safety.md) | [← Back to My Flutter Handbook](./My%20Flutter%20Handbook.md) | [Next: 3. Async, Streams, Event Loop & Isolates ›](./03-Async-Streams-EventLoop-and-Isolates.md)
