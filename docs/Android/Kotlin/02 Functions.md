# 02 Functions

> **Module:** Android → Kotlin\
> **Level:** Intermediate → Senior\
> **Estimated Study Time:** 4--5 Hours

------------------------------------------------------------------------

# Table of Contents

1.  Why Functions Matter
2.  Function Declaration
3.  Parameters
4.  Return Types
5.  Single Expression Functions
6.  Default Arguments
7.  Named Arguments
8.  Variable Arguments (`vararg`)
9.  Local Functions
10. Tail Recursive Functions
11. Infix Functions
12. Operator Functions (Introduction)
13. Higher-Order Functions (Introduction)
14. Function References
15. `Unit` vs `Nothing`
16. Java Interoperability
17. Android Best Practices
18. Performance Notes
19. Common Mistakes
20. Interview Questions
21. Hands-on Assignment
22. Revision Checklist

------------------------------------------------------------------------

# Why Functions Matter

Functions are the primary abstraction mechanism in Kotlin. They improve
readability, encapsulation, reusability and testability.

Senior engineers are expected to write **small, pure, reusable
functions**.

------------------------------------------------------------------------

# Function Declaration

``` kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}
```

-   `fun` declares a function.
-   Parameters are immutable (`val`).
-   Return type follows `:`.

------------------------------------------------------------------------

# Single Expression Functions

``` kotlin
fun square(x: Int) = x * x
```

Use for concise logic.

------------------------------------------------------------------------

# Default Arguments

``` kotlin
fun greet(name: String = "Guest") {
    println("Hello $name")
}

greet()
greet("Ajinkya")
```

Prefer default parameters over overloaded methods.

------------------------------------------------------------------------

# Named Arguments

``` kotlin
fun createUser(
    name: String,
    age: Int,
    city: String
) {}

createUser(
    city = "Pune",
    age = 30,
    name = "Ajinkya"
)
```

Improves readability for APIs with many parameters.

------------------------------------------------------------------------

# vararg

``` kotlin
fun sum(vararg numbers: Int): Int =
    numbers.sum()
```

------------------------------------------------------------------------

# Local Functions

``` kotlin
fun validate(user: User) {

    fun isEmailValid(email: String): Boolean {
        return email.contains("@")
    }

    check(isEmailValid(user.email))
}
```

Useful when helper logic is not reused elsewhere.

------------------------------------------------------------------------

# Tail Recursion

``` kotlin
tailrec fun factorial(
    n: Int,
    result: Long = 1
): Long {

    if (n == 1) return result

    return factorial(
        n - 1,
        result * n
    )
}
```

Benefits

-   Prevents StackOverflowError
-   Optimized by compiler into loop

------------------------------------------------------------------------

# Infix Functions

``` kotlin
infix fun Int.add(value: Int): Int = this + value

val result = 5 add 10
```

Rules

-   Member or extension function
-   Exactly one parameter

------------------------------------------------------------------------

# Unit vs Nothing

## Unit

Equivalent to Java void.

``` kotlin
fun log() {
    println("log")
}
```

## Nothing

Represents a function that never returns.

``` kotlin
fun fail(message: String): Nothing {
    throw IllegalStateException(message)
}
```

------------------------------------------------------------------------

# Function References

``` kotlin
fun printName(name: String) {}

val ref = ::printName
```

Useful in:

-   Compose
-   Flow
-   Collections
-   Callbacks

------------------------------------------------------------------------

# Java Interoperability

Kotlin

``` kotlin
fun greet(name: String = "Guest")
```

Java

``` java
Kt.greet("Ajinkya");
```

If Java callers need overloads, annotate with:

``` kotlin
@JvmOverloads
```

------------------------------------------------------------------------

# Android Best Practices

-   Prefer immutable parameters.
-   Keep functions \<20 lines where practical.
-   Avoid Boolean parameter explosions.
-   Prefer extension functions for utilities.
-   Use descriptive names.
-   Avoid side effects.

------------------------------------------------------------------------

# Performance Notes

-   Prefer inline functions for tiny higher-order APIs.
-   Avoid unnecessary allocations.
-   Use `tailrec` when recursion is deep.
-   Avoid creating temporary collections.

------------------------------------------------------------------------

# Common Mistakes

-   Huge 200-line functions
-   Too many Boolean parameters
-   Deep nesting
-   Mutable shared state
-   Ignoring default arguments

------------------------------------------------------------------------

# Interview Questions

1.  Difference between function and method?
2.  What is a single-expression function?
3.  Default vs named arguments?
4.  What is `tailrec`?
5.  Explain `Unit` vs `Nothing`.
6.  What is `vararg`?
7.  What is an infix function?
8.  What are function references?
9.  Why use `@JvmOverloads`?
10. How do default arguments work in bytecode?

------------------------------------------------------------------------

# Hands-on Assignment

Build a **Calculator Library** implementing:

-   add
-   subtract
-   multiply
-   divide
-   power
-   factorial (tailrec)
-   average(vararg)
-   logging extension functions

------------------------------------------------------------------------

# Revision Checklist

-   [ ] Function syntax
-   [ ] Return types
-   [ ] Default arguments
-   [ ] Named arguments
-   [ ] vararg
-   [ ] Local functions
-   [ ] tailrec
-   [ ] Unit vs Nothing
-   [ ] Function references
-   [ ] Java interoperability

------------------------------------------------------------------------

# Next Chapter

**03 Collections.md**

Topics:

-   List
-   MutableList
-   Set
-   Map
-   Array
-   Collection Transformations
-   Sequences
-   Performance
