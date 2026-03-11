Mappings from Haskell's [`Either`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html) and [`Bifunctor`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Bifunctor.html) types to `kotlin-result`.

* [Either.either](#eithereither)
* [Either.lefts](#eitherlefts)
* [Either.rights](#eitherrights)
* [Either.isLeft](#eitherisleft)
* [Either.isRight](#eitherisright)
* [Either.fromLeft](#eitherfromleft)
* [Either.fromRight](#eitherfromright)
* [Either.partitionEithers](#eitherpartitioneithers)
* [Bifunctor.bimap](#bifunctorbimap)
* [Bifunctor.first](#bifunctorfirst)
* [Bifunctor.second](#bifunctorsecond)

---

### [`Either.either`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:either)

`<V, E, U> Result<V, E>.mapBoth(success: (V) -> U, failure: (E) -> U): U`

If the value is `Ok(V)`, apply the first function to `V`; if it is `Err(E)`, apply the second function to `E`.

```kotlin
val value: String = Ok("he").mapBoth(
    success = { "$it succeeded" },
    failure = { "$it failed" }
)
// value = "he succeeded"
```

---

### [`Either.lefts`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:lefts)

`<V, E, R : Result<V, E>> valuesOf(vararg results: R): List<V>`

Extracts from a set of `Result`s all the `Ok` elements. All the `Ok` elements are extracted in order.

```kotlin
val values: List<String> = valuesOf(
    Ok("hello"),
    Ok("world")
)
// values = [ "hello", "world" ]
```

---

### [`Either.rights`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:rights)

`<V, E, R : Result<V, E>> errorsOf(vararg results: R): List<E>`

Extracts from a set of `Result`s all the `Err` elements. All the `Err` elements are extracted in order.

```kotlin
val errors: List<String> = errorsOf(
    Err("error 1"),
    Err("error 2")
)
// errors = [ "error 1", "error 2" ]
```

---

### [`Either.isLeft`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:isLeft)

Return `true` if the result is `Ok`, `false` otherwise.

```kotlin
val result = Ok(500)
if (result.isOk) {
    println("Result is ok")
}
```

---

### [`Either.isRight`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:isRight)

Return `true` if the result is `Err`, `false` otherwise.

```kotlin
val result = Err(600)
if (result.isErr) {
    println("Result is not ok")
}
```

---

### [`Either.fromLeft`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:fromLeft)

`<V, E> Result<V, E>.getOr(default: V): V`

Return the value of an `Ok`-result or a default value otherwise.

```kotlin
val value: String = Err("error").getOr("default")
// value = "default"
```

---

### [`Either.fromRight`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:fromRight)

`<V, E> Result<V, E>.getErrorOr(default: E): E`

Return the error of an `Err`-result or a default value otherwise.

```kotlin
val error: String = Ok("hello").getErrorOr("world")
// error = "world"
```

---

### [`Either.partitionEithers`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:partitionEithers)

`<V, E> Iterable<Result<V, E>>.partition(): Pair<List<V>, List<E>>`

Partitions an `Iterable` of `Result` into a `Pair` of two `List`s. All the `Ok` elements are extracted, in order, to the first value of the `Pair`. Similarly the `Err` elements are extracted to the second value of the `Pair`.

```kotlin
val pairs: Pair<List<String>, List<String>> = partition(
    Err("c#"),
    Ok("haskell"),
    Err("java"),
    Ok("f#"),
    Err("c"),
    Ok("elm"),
    Err("lua"),
    Ok("clojure"),
    Err("javascript")
)
// pairs.first = [ "haskell", "f#", "elm", "clojure" ]
// pairs.second = [ "c#", "java", "c", "lua", "javascript"]
```

---

### [`Bifunctor.bimap`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Bifunctor.html#v:bimap)

`<V, E, U, F> Result<V, E>.mapEither(success: (V) -> U, failure: (E) -> F): Result<U, F>`

Map over both arguments at the same time.

```kotlin
val result: Result<String, String> = Err("the reckless").mapEither(
    success = { "the wild youth" },
    failure = { "the truth" }
)

// result = Err("the truth")
```

---

### [`Bifunctor.first`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Bifunctor.html#v:first)

`<V, E, U> Result<V, E>.map(transform: (V) -> U): Result<U, E>`

Map covariantly over the first argument (the `Ok` value).

```kotlin
val result = Ok(10).map { it + 20 }
// result = Ok(30)
```

---

### [`Bifunctor.second`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Bifunctor.html#v:second)

`<V, E, F> Result<V, E>.mapError(transform: (E) -> F): Result<V, F>`

Map covariantly over the second argument (the `Err` value).

```kotlin
val result = Err(100).mapError { it * 5 }
// result = Err(500)
```