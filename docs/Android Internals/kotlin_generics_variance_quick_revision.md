# Kotlin Generics & Variance --- Quick Interview Revision

## 1. Generics

-   **Purpose:** Write reusable, type-safe code that works with
    different data types.
-   Avoids repeated implementations and manual type casting.

``` kotlin
class Box<T>(val value: T)

val textBox = Box("Hello")
val numberBox = Box(10)
```

## 2. Variance

Assume `Dog : Animal`.

  -----------------------------------------------------------------------
  Keyword                 Meaning                 Example
  ----------------------- ----------------------- -----------------------
  `out T`                 Covariance ---          `Producer<Dog>` can be
                          producer; returns `T`   used as
                                                  `Producer<Animal>`

  `in T`                  Contravariance ---      `Consumer<Animal>` can
                          consumer; accepts `T`   be used as
                                                  `Consumer<Dog>`

  No modifier             Invariant --- neither   `MutableList<Dog>` is
                          substitution is allowed not a
                                                  `MutableList<Animal>`
  -----------------------------------------------------------------------

``` kotlin
interface Producer<out T> { fun get(): T }
interface Consumer<in T> { fun accept(value: T) }
```

**Remember:** `List` is covariant (`List<out T>`); `MutableList` is
invariant because it both reads and writes values.

## 3. Declaration-site vs Use-site variance

-   **Declaration-site:** variance is declared on the class or
    interface, e.g. `interface Source<out T>`.
-   **Use-site:** variance is applied at a particular usage,
    e.g. `MutableList<out Animal>` or `MutableList<in Dog>`.

## 4. Type Constraints

-   **Upper bound:** restricts a type parameter.

``` kotlin
fun <T : Number> doubleValue(value: T) = value.toDouble()
```

-   **Multiple bounds:** use `where`; `T` must satisfy every constraint.

``` kotlin
fun <T> process(value: T)
    where T : CharSequence, T : Comparable<T> { }
```

-   **Non-null type:** `T : Any` excludes nullable types.

## 5. Star Projection (`*`)

`Box<*>` means a box of an unknown type. You can safely read its value
as `Any?`, but cannot write an arbitrary value.

``` kotlin
fun printBox(box: Box<*>) = println(box.value)
```

## 6. Type Erasure and `reified`

Generic type arguments are generally erased at JVM runtime, so a normal
generic function cannot check `value is T`. Use `inline` with `reified`:

``` kotlin
inline fun <reified T> matches(value: Any) = value is T
```

For nested generic types, `reified` alone does not preserve all type
arguments; a `TypeToken`-style approach may be needed.

## 7. Android / Kotlin examples to remember

-   `List<out T>`: read-only collection can safely expose a subtype as
    its parent type.
-   `Flow<out T>`: Flow is covariant because it emits values.
-   `Repository<T>`: generics help create reusable, type-safe data
    layers.
-   `inline reified T`: useful for type-aware helpers, including some
    JSON parsing and ViewModel APIs.

## 8. Common interview questions

1.  **What problem do generics solve?** Reusable code with compile-time
    type safety and less casting.
2.  **What is covariance?** A subtype generic can be used where the
    parent-type generic is expected; declared with `out`.
3.  **What is contravariance?** A parent-type consumer can be used where
    a subtype consumer is expected; declared with `in`.
4.  **Why is `List` covariant?** It exposes values for reading and does
    not let callers add arbitrary elements.
5.  **Why is `MutableList` invariant?** It supports both reading and
    writing; covariance could allow inserting the wrong subtype.
6.  **What does `where` do?** Adds multiple constraints that a type
    parameter must satisfy.
7.  **What is `*`?** A star projection representing an unknown type
    argument.
8.  **Why use `reified`?** It allows an inline function to access its
    type parameter at runtime.
9.  **What is type erasure?** Generic type arguments are mostly removed
    from JVM runtime type information.
10. **Can `out T` be used as a function parameter?** Not in an input
    position; `out` is for producing values.

## 9. Five-minute final checklist

-   [ ] Explain generics and give a `Box<T>` example.
-   [ ] Explain `out`, `in`, and invariant with producer/consumer
    examples.
-   [ ] Explain why `List` is covariant and `MutableList` invariant.
-   [ ] Differentiate declaration-site and use-site variance.
-   [ ] Write an upper bound and a `where` constraint.
-   [ ] Explain star projection, type erasure, and `reified`.
-   [ ] Relate variance to `Flow<out T>` and Android repositories.

**Interview tip:** Do not just memorize "`out` means producer, `in`
means consumer." Explain the type-safety reason behind each rule.
