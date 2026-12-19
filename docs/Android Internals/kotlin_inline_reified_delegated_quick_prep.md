# Kotlin Quick Preparation: Inline, Reified & Delegated Properties

A short interview revision guide with practical examples.

## 1. Inline Functions

**What is it?**  
The `inline` keyword asks the Kotlin compiler to place the function body at the call site. This can reduce function-call and lambda-object overhead.

```kotlin
inline fun executeTask(task: () -> Unit) {
    println("Starting")
    task()
    println("Finished")
}

fun main() {
    executeTask {
        println("Doing work")
    }
}
```

**Output**
```text
Starting
Doing work
Finished
```

**Remember**
- Useful for higher-order functions that accept lambdas.
- Can reduce lambda allocation and call overhead.
- Inlining can increase generated code size, so it is not automatically better everywhere.

**Interview answer:**  
“An inline function allows the compiler to copy the function body to the call site. It is commonly used with higher-order functions to reduce lambda-related overhead.”

---

## 2. Reified Type Parameters

**What is it?**  
Generic type information is usually erased at runtime. A `reified` type parameter lets an inline function access the actual type at runtime.

```kotlin
inline fun <reified T> isOfType(value: Any): Boolean {
    return value is T
}

fun main() {
    println(isOfType<String>("Hello")) // true
    println(isOfType<Int>(100))        // true
    println(isOfType<String>(100))     // false
}
```

**Android example**

```kotlin
inline fun <reified T : Activity> Context.openActivity() {
    startActivity(Intent(this, T::class.java))
}

// Usage
openActivity<DetailsActivity>()
```

**Remember**
- `reified` is allowed only on type parameters of inline functions.
- It avoids manually passing `Class<T>` or `KClass<T>` in many APIs.
- Useful for type checks, serializers and Android helper functions.

**Interview answer:**  
“Reified preserves access to a generic type inside an inline function, allowing operations such as `value is T` or `T::class` despite type erasure.”

---

## 3. Delegated Properties

**What is it?**  
A delegated property hands its getter and setter behaviour to another object using the `by` keyword.

### Custom delegate

```kotlin
import kotlin.reflect.KProperty

class NameDelegate {
    private var value = "Guest"

    operator fun getValue(
        thisRef: Any?,
        property: KProperty<*>
    ): String = value

    operator fun setValue(
        thisRef: Any?,
        property: KProperty<*>,
        newValue: String
    ) {
        value = newValue
    }
}

class User {
    var name: String by NameDelegate()
}

fun main() {
    val user = User()
    println(user.name) // Guest

    user.name = "Ajinkya"
    println(user.name) // Ajinkya
}
```

**How it works**
- Reading `user.name` calls `getValue()`.
- Assigning `user.name` calls `setValue()`.

### Built-in delegate: `lazy`

Initializes a value only on its first access, then reuses it.

```kotlin
val database by lazy {
    println("Creating database")
    "Database instance"
}

fun main() {
    println("App started")
    println(database)
    println(database)
}
```

**Output**
```text
App started
Creating database
Database instance
Database instance
```

### Built-in delegate: `observable`

Runs a callback whenever the property value changes.

```kotlin
import kotlin.properties.Delegates

var username: String by Delegates.observable("Guest") {
    _, oldValue, newValue ->
    println("$oldValue -> $newValue")
}

fun main() {
    username = "Ajinkya"
    username = "Rahul"
}
```

**Output**
```text
Guest -> Ajinkya
Ajinkya -> Rahul
```

### Android / Jetpack Compose example

```kotlin
var username by remember {
    mutableStateOf("")
}
```

The `by` syntax lets the property read and update the Compose state through delegation.

**Interview answer:**  
“Delegated properties use `by` to delegate property access to another object. The delegate can control how a property is read, written or initialized.”

---

## 4. Quick Comparison

| Feature | Purpose | Key syntax |
|---|---|---|
| Inline | Inline function body at call site; can reduce lambda overhead | `inline` |
| Reified | Access generic type information in an inline function | `reified` |
| Delegated property | Delegate property access behaviour | `by` |
| Lazy | Initialize once, on first access | `by lazy` |
| Observable | React when a property changes | `Delegates.observable` |

---

## 5. Common Interview Follow-ups

**Q1. Can we use `reified` without `inline`?**  
No. Reified type parameters must belong to inline functions.

**Q2. What is the difference between `lazy` and `lateinit`?**
- `lazy` is for a `val`; it initializes on first access and caches the result.
- `lateinit` is for a non-null `var`; you assign it later before accessing it.
- Accessing a `lateinit` property before initialization throws `UninitializedPropertyAccessException`.

**Q3. What functions support a custom property delegate?**  
`getValue()` is needed for reading. `setValue()` is needed for writing a mutable property (`var`).

**Q4. Does `inline` always improve performance?**  
No. It can reduce lambda and call overhead, but excessive inlining can increase code size.

**Q5. Why is `reified` useful in Android?**  
It can simplify generic helper functions, such as creating intents or performing runtime type checks, without passing a class reference explicitly.

---

## 6. Last-minute Revision

- **`inline`** → compiler inserts function body at call site.
- **`reified`** → access the actual generic type at runtime; requires `inline`.
- **`by`** → delegates property getter/setter behaviour.
- **`by lazy`** → initialize on first access, then reuse.
- **`Delegates.observable`** → callback when the property changes.

**Interview tip:** Be ready to explain the problem each feature solves, show a small example, and mention one practical use case. 
