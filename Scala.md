Mappings from Scala's [`Either`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html) and [`MergeableEither`](https://www.scala-lang.org/api/2.12.0/scala/util/Either$$MergeableEither.html) types to `kotlin-result`.

* [Either.isLeft](#eitherisLeft)
* [Either.isRight](#eitherisRight)
* [Either.filterOrElse](#eitherfilterOrElse)
* [Either.flatMap](#eitherflatMap)
* [Either.fold](#eitherfold)
* [Either.foreach](#eitherforeach)
* [Either.getOrElse](#eithergetOrElse)
* [Either.joinRight](#eitherjoinRight)
* [Either.map](#eithermap)
* [Either.toOption](#eithertooption)
* [Either.toTry](#eithertotry)
* [MergeableEither.merge](#mergeableeithermerge)

---

### [`Either.isLeft`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#isLeft:Boolean)

Returns `true` if this is a `Left` (an error).

```kotlin
val result = Err(500)
if (result.isErr) {
    println("Result is not ok")
}
```

---

### [`Either.isRight`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#isRight:Boolean)

Returns `true` if this is a `Right` (a success).

```kotlin
val result = Ok(500)
if (result.isOk) {
    println("Result is ok")
}
```

---

### [`Either.filterOrElse`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#filterOrElse[AA%3E:A](p:B=%3EBoolean,zero:=%3EAA):scala.util.Either[AA,B])

`<V, E> Result<V, E>.toErrorUnless(predicate: (V) -> Boolean, transform: (V) -> E): Result<V, E>`

Returns this `Result` if it is an `Err`, or if the `Ok` value satisfies the given predicate. Otherwise, returns the `Err` produced by `transform`.

```kotlin
val result = Ok(12).toErrorUnless({ it > 10 }) { "value too small" }
// result = Ok(12)

val result = Ok(7).toErrorUnless({ it > 10 }) { "value too small" }
// result = Err("value too small")
```

---

### [`Either.flatMap`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#flatMap[AA>:A,Y](f:B=>scala.util.Either[AA,Y]):scala.util.Either[AA,Y])

`<V, E, U> Result<V, E>.flatMap(transform: (V) -> Result<U, E>): Result<U, E>`

Binds the given function across `Ok`.

```kotlin
val result = Ok(12).flatMap { Ok("flower") }
// result = Ok("flower")

val result = Err(12).flatMap { Ok("flower") }
// result = Err(12)
```

---

### [`Either.fold`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#fold[C](fa:A=>C,fb:B=>C):C)

`<V, E, U> Result<V, E>.mapBoth(success: (V) -> U, failure: (E) -> U): U`

Applies `success` if this is `Ok` or `failure` if this is an `Err`.

```kotlin
val result: Result<Int, Exception> = possiblyFailingOperation()

val message: String = result.mapBoth(
    success = { "Operation produced value: ${it.value}" },
    failure = { "Operation failed with ${it.message}" }
)

logger.info(message)
```

---

### [`Either.foreach`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#foreach[U](f:B=>U):Unit)

`<V, E> Result<V, E>.onOk(action: (V) -> Unit): Result<V, E>`

Executes the given side-effecting function if this is `Ok`.

```kotlin
Ok("hello").onOk { println(it) }
// prints "hello"
```

---

### [`Either.getOrElse`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#getOrElse[BB>:B](or:=>BB):BB)

`<V, E> Result<V, E>.getOr(default: V): V`

Returns the `value` from this `Ok` or the given argument if this is an `Err`.

```kotlin
Ok(12).getOr(17) // 12
Err(12).getOr(17)  // 17
```

---

### [`Either.joinRight`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#joinRight[A1%3E:A,B1%3E:B,C](implicitev:%3C:%3C[B1,scala.util.Either[A1,C]]):scala.util.Either[A1,C])

`<V, E> Result<Result<V, E>, E>.flatten(): Result<V, E>`

Flattens a nested `Result`. Joins a `Result` through `Ok`.

```kotlin
val result = Ok(Ok("hello")).flatten()
// result = Ok("hello")
```

---

### [`Either.map`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#map[Y](f:B=>Y):scala.util.Either[A,Y])

`<V, E, U> Result<V, E>.map(transform: (V) -> U): Result<U, E>`

The given function is applied if this is `Ok`.

```kotlin
Ok(12).map { "flower" } // Result: Ok("flower")
Err(12).map { "flower" }  // Result: Err(12)
```

---

### [`Either.toOption`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#toOption:Option[B])

`<V, E> Result<V, E>.get(): V?`

Returns the value if it exists or `null` if this is an `Err`.

---

### [`Either.toTry`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#toTry(implicitev:%3C:%3C[A,Throwable]):scala.util.Try[B])

`<V, E : Throwable> Result<V, E>.getOrThrow(): V`

Converts to a value by returning the `Ok` value, or throwing the `Err` if it is a `Throwable`.

```kotlin
val value = Ok("hello").getOrThrow()
// value = "hello"

Err(IllegalStateException("boom")).getOrThrow()
// throws IllegalStateException("boom")
```

---

### [`MergeableEither.merge`](https://www.scala-lang.org/api/2.12.0/scala/util/Either$$MergeableEither.html#merge:A)

`<V : U, E : U, U> Result<V, E>.merge(): U`

Allows use of a `merge` method to extract values from `Result` instances regardless of whether they are `Ok` or `Err`.

```kotlin
val ok = Ok(listOf(1, 2, 3)) as Result<List<Int>, Set<Int>>
val err = Err(setOf(4, 5, 6)) as Result<List<Int>, Set<Int>>
val mergedOk: Collection<Int> = ok.merge() // listOf<Int>(1, 2, 3)
val mergedErr: Collection<Int> = err.merge() // setOf<Int>(4, 5, 6)
```