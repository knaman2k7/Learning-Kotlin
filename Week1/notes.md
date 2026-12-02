# Week 1 — Kotlin Basics, Functions and Classes
**Lectures 1 & 2**

Introduces Kotlin's syntax, type system, conditional expressions, strings and pairs, followed by classes, constructors, methods, operator overloading and enums. The emphasis is on Kotlin-specific features rather than general OOP principles.

## 1. Functions and Types

### Function declarations

```kotlin
fun square(x: Int): Int = x * x          // Expression body

fun square(x: Int): Int {                 // Block body
    return x * x
}
```

- `fun` declares a function; `name: Type` declares a parameter.
- `: Int` specifies the return type; expression bodies can infer it.
- Block bodies require `return` when returning a value.
- `Unit` corresponds roughly to Java's `void`; it can be omitted.
- Entry point: `fun main() { ... }`.
- Named arguments: `square(x = 5)`.

### Variables and basic types

```kotlin
val x: Int = 10       // Read-only reference
var y: Double = 2.5   // Reassignable variable
val result = x.toDouble() + y
```

- Types include `Int`, `Double`, `Boolean`, `Char`, `String`.
- `val` prevents reassignment, not necessarily object mutation.
- Numeric conversion is explicit: `toDouble()`, `toInt()`.
- Kotlin types are capitalised.

## 2. Conditional Expressions

`if` and `when` can return values.

```kotlin
fun difference(x: Int, y: Int): Int =
    if (x > y) x - y else y - x

fun signum(x: Int): Int = when {
    x > 0 -> 1
    x == 0 -> 0
    else -> -1
}
```

- `->` separates a `when` condition from its result.
- `when` evaluates the first matching branch.
- An `else` is needed when a `when` expression is otherwise non-exhaustive.
- No ternary `?:` operator (this has a different meaning in Kotlin).

## 3. Strings and Pairs

### Strings

```kotlin
val name = "kotlin"
name[0]                 // 'k': Char
name.uppercase()        // "KOTLIN"
name.substring(1)       // "otlin"
name.startsWith("k")    // true
"Hello $name"           // String interpolation
```

- Strings are immutable; transformations return new strings.
- Indexing is zero-based; invalid indices throw exceptions.
- `$variable` inserts a value; `${expression}` evaluates an expression.
- `substring(1)` takes characters from index 1 onwards.

### Pairs and destructuring

```kotlin
val point: Pair<Int, Int> = 3 to 4
val (x, y) = point

point.first     // 3
point.second    // 4
```

- `to` constructs a `Pair<A, B>`, equivalent to `Pair(3, 4)`.
- `<Int, Int>` specifies generic type arguments.
- Destructuring uses `component1()` and `component2()`.

## 4. Classes and Constructors

```kotlin
class Circle(
    val x: Double,
    val y: Double,
    var radius: Double
) {
    fun area(): Double = Math.PI * radius * radius

    fun scaleBy(factor: Double) {
        radius *= factor
    }
}

val circle = Circle(2.0, 3.0, 5.0)
circle.scaleBy(2.0)
```

- Primary constructors appear in the class declaration.
- Constructor parameters become properties only with `val` or `var`.
- `val` properties cannot be reassigned; `var` properties can.
- Objects are instantiated without `new`.
- Methods use `fun` and can access properties directly.
- Decide whether operations mutate an object or return a new one.

### Type aliases

```kotlin
typealias Point = Pair<Int, Int>
val position: Point = 3 to 4
```

`typealias` gives an existing type another name; it **does not create a distinct type**. A `Pair<Int, Int>` can be passed wherever `Point` is expected.

## 5. Overriding and Operator Overloading

```kotlin
class Point2D(val x: Int, val y: Int) {
    override fun toString(): String = "($x, $y)"

    operator fun plus(other: Point2D): Point2D =
        Point2D(x + other.x, y + other.y)

    operator fun component1(): Int = x
    operator fun component2(): Int = y
}

val p = Point2D(2, 3) + Point2D(4, 5)
val (x, y) = p
```

- `override` replaces an inherited method implementation.
- `operator fun plus` enables `a + b` (calls `a.plus(b)`).
- `componentN()` enables positional destructuring.
- Overloading means multiple functions with the same name but different parameters; overriding changes inherited behaviour.
- Ordinary classes do not automatically generate `toString()`, operators or destructuring functions.

## 6. Enum Classes

```kotlin
enum class Day(val fullName: String) {
    MON("Monday"),
    SAT("Saturday"),
    SUN("Sunday");

    fun isWeekend(): Boolean =
        this == SAT || this == SUN
}
```

- Enum constants are instances of the enum class.
- Enums can have constructor properties and methods.
- Use `;` after the constants when declaring methods or other members.
- Access using `Day.SAT`, `Day.SAT.fullName` or `Day.SAT.isWeekend()`.

## Things to Remember

- [ ] `fun f(x: Int): Int = expression` versus block body with `return`.
- [ ] `val` prevents reassignment; `var` permits it.
- [ ] `if` and `when` are expressions; `when` uses `->`.
- [ ] String interpolation uses `$name` or `${expression}`.
- [ ] `a to b` constructs a pair; `.first`, `.second` access its elements.
- [ ] `typealias` is an alias, not a new type.
- [ ] Constructor parameters need `val`/`var` to become properties.
- [ ] `override` replaces inherited behaviour; `operator` enables operator syntax.
- [ ] Destructuring relies on `componentN()` functions.
- [ ] Enums can contain properties and methods.
