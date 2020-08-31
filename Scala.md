Mappings from Scala's [`Either`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html) and [`MergeableEither`](https://www.scala-lang.org/api/2.12.0/scala/util/Either$$MergeableEither.html) types to `kotlin-result`.

* [Either.fold](#eitherfold)
* [Either.getOrElse](#eithergetorelse)
* [Either.map](#eithermap)
* [Either.toOption](#eithertooption)
* [MergeableEither.merge](#mergeableeithermerge)

---

### [`Either.fold`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#fold[C](fa:A=>C,fb:B=>C):C)

`<V, E, U, F> Result<V, E>.mapEither(success: (V) -> U, failure: (E) -> F): Result<U, F>`

Applies `success` if this is `Ok` or `failure` if this is an `Err`.

```kotlin
val result: Result<Int, Exception> = possiblyFailingOperation()

val message: String = result.mapEither(
    success = { "Operation produced value: ${it.value}" },
    failure = { "Operation failed with ${it.message}" }
)

logger.info(message)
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

### [`Either.map`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#map[Y](f:B=>Y):scala.util.Either[A,Y])

`<V, E, U> Result<V, E>.andThen(transform: (V) -> Result<U, E>): Result<U, E>`

The given function is applied if this is `Ok`.

```kotlin
Ok(12).andThen { "flower" } // Result: Ok("flower")
Err(12).andThen { "flower" }  // Result: Err(12)
```

---
### [`Either.toOption`](http://www.scala-lang.org/api/2.12.0/scala/util/Either.html#toOption:Option[B])

`<V, E> Result<V, E>.get(): V?`

Returns the value if it exists or `null` if this is an `Err`.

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