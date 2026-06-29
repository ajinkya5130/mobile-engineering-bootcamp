# 01 Kotlin Basics

> **Module:** Android → Kotlin  
> **Level:** Foundation (Interview-Oriented)  
> **Estimated Study Time:** 2–3 Hours

---

# Objective

This chapter builds a strong Kotlin foundation required for advanced Android topics like Coroutines, Flow, Jetpack Compose, KMP, and System Design.

## Learning Outcomes

- Understand Kotlin syntax
- Use immutable and mutable variables correctly
- Understand Kotlin's type system
- Master null safety
- Write idiomatic Kotlin functions
- Work with collections
- Understand classes and constructors

---

# Why Kotlin?

Kotlin is Google's preferred language for Android because it provides:

- Concise syntax
- Null safety
- Java interoperability
- Functional programming support
- Coroutines
- Extension functions
- DSL support
- Kotlin Multiplatform

---

# Official Documentation

- https://kotlinlang.org/docs/home.html
- https://kotlinlang.org/docs/basic-syntax.html
- https://developer.android.com/kotlin

---

# Recommended Reading

## Official
- JetBrains Kotlin Blog
  https://blog.jetbrains.com/kotlin/

## Community
- ProAndroidDev (Kotlin)
- Android Developers on Medium
- Kotlin Weekly

---

# Learning Roadmap

```text
Variables
    ↓
Functions
    ↓
Control Flow
    ↓
Null Safety
    ↓
Classes
    ↓
Collections
    ↓
Lambdas
    ↓
Extension Functions
    ↓
Generics
    ↓
Coroutines
```

---

# 1. Hello World

```kotlin
fun main() {
    println("Hello Kotlin")
}
```

---

# 2. Variables

## val (Immutable)

```kotlin
val name = "Ajinkya"
```

Prefer `val` whenever possible.

## var (Mutable)

```kotlin
var age = 28
age++
```

### Interview Question

Why should `val` be preferred over `var`?

---

# 3. Data Types

Primitive

- Int
- Long
- Float
- Double
- Boolean
- Char
- Byte
- Short

Reference

- String
- Array
- List
- Map
- Set
- Custom Objects

### Type Inference

```kotlin
val number = 10
```

The compiler infers `Int`.

---

# 4. Null Safety

```kotlin
var name: String? = null
```

Safe Call

```kotlin
name?.length
```

Elvis Operator

```kotlin
val length = name?.length ?: 0
```

Not-null Assertion

```kotlin
name!!
```

Avoid `!!` unless you are absolutely certain the value is non-null.

---

# 5. String Templates

```kotlin
val name = "Ajinkya"

println("Hello $name")
println("${2 + 5}")
```

---

# 6. Operators

- Arithmetic
- Comparison
- Logical
- Assignment
- Range (`..`, `until`, `downTo`, `step`)

---

# 7. If Expression

```kotlin
val max = if (a > b) a else b
```

Unlike Java, `if` is an expression.

---

# 8. When Expression

```kotlin
when(day){
    1 -> "Monday"
    2 -> "Tuesday"
    else -> "Unknown"
}
```

---

# 9. Loops

```kotlin
for(i in 1..10){}
for(i in 10 downTo 1){}
for(i in 1 until 10){}
```

---

# 10. Functions

```kotlin
fun add(a:Int,b:Int):Int{
    return a+b
}
```

Single-expression function

```kotlin
fun add(a:Int,b:Int)=a+b
```

Also learn:

- Default Arguments
- Named Arguments
- Vararg
- Infix Functions
- Tail Recursion

---

# 11. Basic Collections

```kotlin
val list = listOf(1,2,3)
val mutable = mutableListOf(1,2,3)
```

---

# 12. Basic Classes

```kotlin
class User(
    val id:Int,
    val name:String
)
```

---

# Hands-on Assignment

Build a **Student Management Console** supporting:

- Add Student
- Remove Student
- Update Student
- Search Student
- Display All Students

Use:

- Classes
- MutableList
- Functions
- Null Safety
- when expression

---

# Interview Questions

1. Why Kotlin over Java?
2. Difference between `val` and `var`?
3. What is type inference?
4. Explain null safety.
5. Difference between `?.`, `?:`, and `!!`?
6. Difference between `==` and `===`?
7. Why are Kotlin classes final by default?
8. What is a primary constructor?
9. What is a data class?
10. Why is `when` preferred over `switch`?

---

# Common Mistakes

- Overusing `!!`
- Using `var` everywhere
- Writing Java-style Kotlin
- Ignoring immutable collections

---

# Revision Checklist

- [ ] Variables
- [ ] Data Types
- [ ] Null Safety
- [ ] Functions
- [ ] Collections
- [ ] Classes
- [ ] Control Flow
- [ ] Practice Assignment
- [ ] Interview Questions

---

# Next Chapter

**02 Functions.md**

Topics:
- Higher-order Functions
- Lambdas
- Inline Functions
- Extension Functions
- Function Types
- Tail Recursion
- Scope Functions
