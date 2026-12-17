# Kotlin Generics, Variance, and Type Constraints

## Advanced Revision Notes and Android Interview Preparation

**Target:** Senior Android Engineer / SDE 3\
**Focus:** Kotlin language fundamentals, API design, collections,
Coroutines/Flow, repositories, and interview problem-solving.

------------------------------------------------------------------------

## 1. Generics: the purpose

Generics let a class, interface, or function work with a family of types
while preserving compile-time type safety.

### Without generics

``` kotlin
class RawBox {
    var value: Any? = null
}

val box = RawBox()
box.value = "Hello"
val text = box.value as String
```

The caller must cast. A wrong cast can fail at runtime.

### With generics

``` kotlin
class Box<T>(var value: T)

val stringBox = Box("Hello") // Box<String>
val intBox = Box(42)         // Box<Int>

val text: String = stringBox.value
```

`T` is a type parameter. The compiler infers it from constructor
arguments or call-site context.

### Generic functions

``` kotlin
fun <T> identity(value: T): T = value

val name = identity("Kotlin") // T is String
val count = identity(7)       // T is Int
```

The type parameter is declared before the function name. A generic
function can have multiple type parameters:

``` kotlin
fun <K, V> pair(key: K, value: V): Pair<K, V> = key to value
```

### Generic repository example

``` kotlin
interface Repository<T : Any> {
    suspend fun get(id: String): T
    suspend fun save(value: T)
}

data class User(val id: String, val name: String)

class UserRepository : Repository<User> {
    override suspend fun get(id: String): User =
        User(id, "Example")

    override suspend fun save(value: User) {
        // Persist user
    }
}
```

**Design point:** Generics are useful when the behavior is genuinely
reusable across types. Avoid creating a highly abstract generic
repository merely to remove a few lines; abstractions should express
stable domain behavior.

------------------------------------------------------------------------

## 2. Variance: the central idea

Given:

``` kotlin
open class Animal
class Dog : Animal()
class Cat : Animal()
```

`Dog` is a subtype of `Animal`, but Kotlin does not automatically make
`Container<Dog>` a subtype of `Container<Animal>`. Generic types are
invariant by default unless their declaration or use-site projection
says otherwise.

Variance answers: **If `Dog` is an `Animal`, what relationship should
exist between `Producer<Dog>` and `Producer<Animal>`?**

### 2.1 Covariance --- `out T`

A covariant type preserves the subtype direction:

`Producer<Dog>` can be used where `Producer<Animal>` is expected.

``` kotlin
interface Producer<out T> {
    fun produce(): T
}

class DogProducer : Producer<Dog> {
    override fun produce(): Dog = Dog()
}

val producer: Producer<Animal> = DogProducer()
val animal: Animal = producer.produce()
```

Why safe? The producer only gives values to the caller. A `Dog` is
always an `Animal`.

The compiler prevents using `T` in an unsafe input position:

``` kotlin
interface Producer<out T> {
    fun produce(): T
    // fun consume(value: T) // Error: T is in an input position
}
```

**Common Kotlin examples:** `List<out E>`, `Sequence<out T>`, and
`Flow<out T>` are covariant.

``` kotlin
val dogs: List<Dog> = listOf(Dog())
val animals: List<Animal> = dogs
```

`List` is read-only through its interface, so it does not expose an
operation to insert an arbitrary `Animal` into a `List<Dog>`.

### 2.2 Contravariance --- `in T`

A contravariant type reverses the subtype direction:

`Consumer<Animal>` can be used where `Consumer<Dog>` is expected.

``` kotlin
interface Consumer<in T> {
    fun consume(value: T)
}

class AnimalConsumer : Consumer<Animal> {
    override fun consume(value: Animal) {
        println("Consumed an animal")
    }
}

val dogConsumer: Consumer<Dog> = AnimalConsumer()
dogConsumer.consume(Dog())
```

Why safe? A consumer that accepts every `Animal` can certainly accept a
`Dog`.

Typical examples include function input types:

``` kotlin
val consumeAnimal: (Animal) -> Unit = { println(it) }
val consumeDog: (Dog) -> Unit = consumeAnimal
```

A function type `(Animal) -> Unit` can stand in for `(Dog) -> Unit`,
because it can handle every Dog.

### 2.3 Invariance

An invariant type has no subtype relationship between its differently
parameterized forms.

``` kotlin
class MutableBox<T>(var value: T)

val dogBox: MutableBox<Dog> = MutableBox(Dog())
// val animalBox: MutableBox<Animal> = dogBox // Error
```

If the assignment were allowed, code could write a `Cat` through
`animalBox`, corrupting the original `MutableBox<Dog>`.

**Rule of thumb** - `out`: producer; values come out. - `in`: consumer;
values go in. - Neither: invariant; often needed when a type both reads
and writes `T`.

------------------------------------------------------------------------

## 3. Declaration-site and use-site variance

### Declaration-site

Variance is part of the generic declaration and applies wherever that
type is used:

``` kotlin
interface Source<out T>
interface Sink<in T>
```

### Use-site variance (type projections)

A projection restricts how a particular use of an invariant generic type
may be accessed:

``` kotlin
fun printAnimals(items: MutableList<out Animal>) {
    items.forEach(::println)
    // items.add(Dog()) // Not allowed: the actual list might be MutableList<Cat>
}

fun addDogs(items: MutableList<in Dog>) {
    items.add(Dog())
}
```

For `MutableList<out Animal>`, reading produces an `Animal`, but adding
a specific animal is unsafe. For `MutableList<in Dog>`, adding a Dog is
safe; reading gives only `Any?` because the actual element type could be
`Dog`, `Animal`, or a supertype of Dog.

Kotlin's `List` is already covariant, so `List<out Animal>` is generally
redundant. Projections are especially useful for invariant types such as
`MutableList`.

  -----------------------------------------------------------------------
  Form                                Practical meaning
  ----------------------------------- -----------------------------------
  `MutableList<out Animal>`           Read Animals safely; do not add an
                                      Animal

  `MutableList<in Dog>`               Add Dogs safely; reads are `Any?`

  `List<Animal>`                      Read-only list of Animals

  `MutableList<Animal>`               Mutable list whose element type is
                                      exactly Animal
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Type constraints and bounds

### 4.1 Upper bound

A type parameter can be constrained to a type and its subtypes:

``` kotlin
fun <T : Number> asDouble(value: T): Double =
    value.toDouble()

asDouble(10)
asDouble(10.5)
// asDouble("10") // Compile-time error
```

A type parameter has one class upper bound. If no explicit bound is
specified, the default upper bound is `Any?`.

### 4.2 Multiple bounds with `where`

``` kotlin
interface Printable {
    fun print()
}

interface Persistable {
    fun persist()
}

fun <T> process(value: T)
    where T : Printable,
          T : Persistable {
    value.print()
    value.persist()
}
```

`T` must satisfy both constraints.

### 4.3 Non-null type parameter

``` kotlin
fun <T : Any> requireValue(value: T): T = value
```

`T : Any` prevents a nullable type argument. It does not mean the value
can never be null if the API separately accepts `T?`; it constrains the
type parameter itself.

### 4.4 Comparable constraint

``` kotlin
fun <T : Comparable<T>> maxOfTwo(a: T, b: T): T =
    if (a >= b) a else b
```

This enables comparison because the compiler knows `T` implements
`Comparable<T>`.

### 4.5 Recursive bounds (F-bounded polymorphism)

``` kotlin
fun <T : Comparable<T>> sortPair(a: T, b: T): Pair<T, T> =
    if (a <= b) a to b else b to a
```

The bound refers to the type parameter itself. This pattern appears in
APIs that need operations defined in terms of the implementing type.

------------------------------------------------------------------------

## 5. Star projection --- `*`

A star projection means the generic argument is unknown, but Kotlin
still enforces safe access.

``` kotlin
class Box<T>(val value: T)

fun inspect(box: Box<*>) {
    val value: Any? = box.value
    println(value)
}

inspect(Box("Kotlin"))
inspect(Box(42))
```

For a covariant producer, `Box<*>` can be read as an `Any?`. For an
invariant or contravariant generic, the compiler applies the safe
projection implied by the declaration. You cannot write an arbitrary
value because the actual type is unknown.

  Type                Meaning
  ------------------- ---------------------------------------
  `Box<String>`       Box whose type argument is String
  `Box<Any>`          Box whose type argument is Any
  `Box<*>`            Box with an unknown type argument
  `Box<out Animal>`   Producer projection bounded by Animal
  `Box<in Dog>`       Consumer projection accepting Dog

Do not confuse `Box<*>` with `Box<Any>`: the latter says the type
argument is `Any`; the former says it is some unknown type.

------------------------------------------------------------------------

## 6. Type erasure and `reified`

On the JVM, generic type arguments are generally erased at runtime. A
normal generic function cannot check `value is T`:

``` kotlin
fun <T> matches(value: Any): Boolean {
    // return value is T // Error: cannot check for erased type T
    return false
}
```

An inline function can declare a reified type parameter:

``` kotlin
inline fun <reified T> matches(value: Any): Boolean =
    value is T

matches<String>("Kotlin") // true
matches<Int>("Kotlin")    // false
```

`reified` makes the type parameter available to the inlined call site.
Reified does not recover arbitrary nested generic arguments at runtime:
checking `value is List<String>` still cannot reliably distinguish it
from `List<Int>` due to erasure.

### Android examples

``` kotlin
inline fun <reified T : ViewModel> viewModel(
    factory: ViewModelProvider.Factory
): T {
    return ViewModelProvider(
        /* ViewModelStoreOwner */
    , factory)[T::class.java]
}
```

The snippet illustrates the use of `T::class.java`; a real helper must
receive the correct `ViewModelStoreOwner` and follow the project's
lifecycle/API requirements.

For JSON with nested generic types, a `Class<T>` alone is insufficient.
Libraries such as Gson use a type token mechanism to preserve generic
type metadata in a reflective `Type` representation.

------------------------------------------------------------------------

## 7. Generics in Kotlin collections, functions, and Flow

### Read-only `List` versus `MutableList`

``` kotlin
fun printNames(names: List<CharSequence>) {
    names.forEach(::println)
}

val strings: List<String> = listOf("A", "B")
printNames(strings) // Valid: List is covariant
```

`List` exposes read operations. `MutableList` also exposes writes, so it
is invariant:

``` kotlin
val mutableStrings: MutableList<String> = mutableListOf("A")
// val mutableChars: MutableList<CharSequence> = mutableStrings // Error
```

### Function type variance

For `(Input) -> Output`, the input is contravariant and the output is
covariant:

``` kotlin
val animalHandler: (Animal) -> Dog = { Dog() }
val dogHandler: (Dog) -> Animal = animalHandler
```

A function that accepts a broader input and returns a narrower output
can be used where a function accepting a narrower input and returning a
broader output is required.

### Flow

Kotlin's `Flow<out T>` is covariant because its public contract emits
values of `T` to collectors. A `Flow<Dog>` can be used as a
`Flow<Animal>`.

``` kotlin
fun observeAnimals(): Flow<Animal> {
    val dogFlow: Flow<Dog> = flowOf(Dog())
    return dogFlow
}
```

A `Flow` is not the same as a mutable collection. Its
emission/collection contract and operators determine how values move
through the stream.

### Generic transformation

``` kotlin
fun <T, R> transform(
    input: T,
    operation: (T) -> R
): R = operation(input)
```

`T` is the input type and `R` is the result type. The function type
consumes `T` and produces `R`.

------------------------------------------------------------------------

## 8. Common mistakes and interview traps

1.  **Assuming generic types inherit automatically:** `Dog` is an
    `Animal`, but `MutableList<Dog>` is not a `MutableList<Animal>`.
2.  **Calling Kotlin `List` immutable:** `List` is a read-only
    interface, not a guarantee that the underlying collection cannot
    change through another reference.
3.  **Thinking `out` means "return only" in every syntactic context:**
    It is a declaration-site variance rule; compiler rules also consider
    nested generic and function-type positions.
4.  **Confusing `*` with `Any`:** star projection means unknown type
    argument, not a known `Any` argument.
5.  **Assuming `reified` defeats all erasure:** nested generic arguments
    are still erased.
6.  **Using `in` and `out` without considering API operations:** decide
    whether the API consumes, produces, or both consumes and produces
    `T`.
7.  **Over-generalizing repositories:** generic abstractions should
    simplify meaningful repeated behavior, not hide domain-specific
    operations.

------------------------------------------------------------------------

# 9. Interview question bank

Use these questions for active recall. Explain the reasoning and, where
relevant, write a compiling example.

## A. Fundamentals

1.  What problem do generics solve in Kotlin?
2.  What is the difference between `Box<Any>` and `Box<*>`?
3.  How does type inference determine a generic function's type
    argument?
4.  Can a generic class have more than one type parameter?
5.  What is the default upper bound of a Kotlin type parameter?
6.  What does `T : Any` guarantee?
7.  When would you choose a generic function over a generic class?
8.  What are the trade-offs of a generic repository abstraction?

## B. Variance and projections

9.  Why are Kotlin generic classes invariant by default?
10. Explain covariance using `List<Dog>` and `List<Animal>`.
11. Why is `List` covariant but `MutableList` invariant?
12. Explain `out` and `in` using producer and consumer examples.
13. Why can `Consumer<Animal>` be assigned to `Consumer<Dog>`?
14. What compiler error occurs if an `out T` is used as a function
    parameter?
15. What does `MutableList<out Animal>` allow you to do?
16. What does `MutableList<in Dog>` allow you to do?
17. What is declaration-site variance versus use-site variance?
18. What is the difference between `List<Animal>` and
    `List<out Animal>`?
19. How does variance work in function types?
20. What does `@UnsafeVariance` do, and why should it be used
    cautiously?

## C. Constraints and type system

21. How do you define an upper bound?
22. When do you use a `where` clause?
23. Can a type parameter have multiple interface bounds?
24. Explain `T : Comparable<T>`.
25. What is F-bounded polymorphism?
26. How would you constrain a generic API to non-null values?
27. How would you design a function that accepts only types implementing
    two interfaces?
28. What is the difference between a nullable type argument and a
    nullable type parameter bound?

## D. Star projection and type erasure

29. What does `Box<*>` mean?
30. What can you safely read from a `Box<*>`?
31. Why can you not add an arbitrary value to a star-projected mutable
    collection?
32. What is type erasure on the JVM?
33. Why does `value is T` fail in an ordinary generic function?
34. What does `inline` enable for `reified`?
35. Can `reified` distinguish `List<String>` from `List<Int>` at
    runtime?
36. When would you use `KClass<T>`, `Class<T>`, or `TypeToken`?

## E. Android, architecture, and Flow

37. Why is `Flow<out T>` covariant?
38. How does variance help when exposing `Flow<Dog>` as `Flow<Animal>`?
39. How would you design a reusable `Repository<T>` without leaking
    implementation details?
40. Should a generic repository expose `MutableStateFlow<T>`? Discuss
    encapsulation and API design.
41. How would you model a generic network result such as `Result<T>`?
42. How can `inline reified` simplify a JSON parsing or dependency
    lookup API?
43. Why is `T::class.java` not enough for nested generic JSON types?
44. How would you design a type-safe event handler registry using
    contravariance?
45. What risks arise when a generic API exposes mutable collections?

------------------------------------------------------------------------

# 10. Coding exercises

Try each exercise before reading the suggested direction. Compile your
solution in Kotlin.

### Exercise 1 --- Covariant source

Create `Source<out T>` with a `get(): T` method. Implement `DogSource`
and assign it to `Source<Animal>`.

**Checks:** declaration-site covariance; producer-only API.

### Exercise 2 --- Contravariant handler

Create `Handler<in T>` with `handle(value: T)`. Implement
`AnimalHandler`, then assign it to `Handler<Dog>`.

**Checks:** reversed subtype relationship; consumer-only API.

### Exercise 3 --- Safe list API

Write a function that accepts `MutableList<out Animal>` and prints every
item. Explain why adding a `Dog` is rejected.

**Checks:** use-site projection and write safety.

### Exercise 4 --- Consumer list API

Write a function that accepts `MutableList<in Dog>`, adds two Dogs, and
explains the type of an element read from the list.

**Checks:** lower-bounded projection and safe reads.

### Exercise 5 --- Multiple bounds

Write `fun <T> persistAndPrint(value: T)` where `T` implements both
`Persistable` and `Printable`.

**Checks:** `where` constraints.

### Exercise 6 --- Reified type check

Write `inline fun <reified T> Any?.isOfType(): Boolean` and test it with
String, Int, and null.

**Checks:** nullability and reified runtime checks.

### Exercise 7 --- Generic Flow mapper

Write a function that transforms `Flow<T>` into `Flow<R>` using a
suspend transformation lambda.

**Checks:** generic parameters, suspend function types, Flow operators.

### Exercise 8 --- Generic result wrapper

Design a sealed result type for success, loading, and failure, where
success carries `T`. Explain whether the type parameter should be
covariant and why.

**Checks:** API variance and type-safe result modeling.

------------------------------------------------------------------------

# 11. Short answer key and reasoning checkpoints

1.  `List<Dog>` to `List<Animal>` is valid because `List` is covariant.
2.  `MutableList<Dog>` to `MutableList<Animal>` is invalid because
    mutable lists are invariant.
3.  `MutableList<out Animal>` is safe to read as Animals, but cannot
    accept a Dog through that reference.
4.  `MutableList<in Dog>` can accept Dogs; reads are `Any?`.
5.  `Consumer<Animal>` can be assigned to `Consumer<Dog>` because it can
    consume every Dog.
6.  `T : Number` restricts `T` to Number and its subtypes.
7.  `where T : A, T : B` requires both bounds.
8.  `T : Any` makes the type argument non-null.
9.  `Box<*>` has an unknown type argument; it is not equivalent to
    `Box<Any>`.
10. `reified` requires an inline function and does not restore nested
    generic arguments erased on the JVM.
11. Function input types are contravariant; function return types are
    covariant.
12. `Flow<out T>` can safely expose a more specific emitted type as a
    broader type.

------------------------------------------------------------------------

# 12. Suggested 5-session revision plan

  -----------------------------------------------------------------------
  Session                 Focus                   Practice output
  ----------------------- ----------------------- -----------------------
  1                       Generics, inference,    Implement generic Box,
                          bounds                  Repository, and
                                                  transform

  2                       `out`, `in`, invariance Draw subtype
                                                  assignments and explain
                                                  why each compiles/fails

  3                       Projections, star       Implement read-only and
                          projection              consumer collection
                                                  APIs

  4                       Erasure, `inline`,      Build runtime
                          `reified`               type-check and JSON
                                                  type examples

  5                       Flow and Android design Explain `Flow<out T>`
                                                  and design a generic
                                                  result/repository API
  -----------------------------------------------------------------------

## Self-assessment rubric

Rate each area from 1 (cannot explain) to 5 (can explain, implement, and
defend trade-offs):

-   [ ] Generic classes and functions
-   [ ] Type inference and multiple parameters
-   [ ] Covariance (`out`)
-   [ ] Contravariance (`in`)
-   [ ] Invariance and mutable API safety
-   [ ] Declaration-site and use-site variance
-   [ ] Star projections
-   [ ] Upper bounds and `where`
-   [ ] Type erasure and reified
-   [ ] Function type variance
-   [ ] Flow variance and operators
-   [ ] Android API and repository design

**Interview readiness target:** For each concept, be able to (1) define
it in one or two sentences, (2) write a small compiling example, (3)
explain a compilation error, and (4) connect it to a production API
decision.

------------------------------------------------------------------------

## Further reading

-   Kotlin documentation --- Generics:
    https://kotlinlang.org/docs/generics.html
-   Kotlin documentation --- Type casts and type checks:
    https://kotlinlang.org/docs/typecasts.html
-   Kotlin API --- `List`:
    https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/
-   Kotlin API --- `Flow`:
    https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-flow/

**Final interview tip:** Do not stop at "`out` is covariance and `in` is
contravariance." Demonstrate the safe operations each API permits,
explain the subtype direction, and show how the compiler prevents an
unsafe write.
