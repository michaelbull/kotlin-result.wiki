Mappings from Haskell's [`Either`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html) and [`Bifunctor`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Bifunctor.html) types to `kotlin-result`.

---

### [`Either.either`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:either)

`<V, E, U> Result<V, E>.mapBoth(success: (V) -> U, failure: (E) -> U): U`

If the value is `Ok(V)`, apply the first function to `V`; if it is `Error(E)`, apply the second function to `E`.

```kotlin
val value: String = Ok("he").mapBoth(
    success = { "$it succeeded" },
    failure = { "$it failed" }
)
// value = "he succeeded"
```

---

### [`Either.lefts`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:lefts)

`<V, E> Iterable<Result<V, E>>.getAll(): List<V>`

Extracts from an `Iterable` of `Result` all the `Ok` elements. All the `Ok` elements are extracted in order.

```kotlin
val values: List<String> = getAll(
    Ok("hello"),
    Ok("world")
)
// values = [ "hello", "world" ]
```

---

### [`Either.rights`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:rights)

`<V, E> Iterable<Result<V, E>>.getAllErrors(): List<E>`

Extracts from an `Iterable` of `Result` all the `Error` elements. All the `Error` elements are extracted in order.

```kotlin
val errors: List<String> = getAllErrors(
    Error("error 1"),
    Error("error 2")
)
// errors = [ "error 1", "error 2" ]
```

---

### [`Either.isLeft`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:isLeft)

Return `true` if the result is a `Ok`, `false` otherwise.

```kotlin
val result = Ok(500)
if (result is Ok) {
    println("Result is ok")
}
```

---

### [`Either.isRight`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:isRight)

Return `true` if the result is a `Error`, `false` otherwise.

```kotlin
val result = error(600)
if (result is Error) {
    println("Result is not ok")
}
```

---

### [`Either.fromLeft`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:fromLeft)

`<V, E> Result<V, E>.getOr(default: V): V`

Return the value of an `Ok`-result or a default value otherwise.

```kotlin
val value: String = Error("error").getOr("default")
// value = "default"
```

---

### [`Either.fromRight`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:fromRight)

`<V, E> Result<V, E>.getErrorOr(default: E): E`

Return the error of an `Error`-result or a default value otherwise.

```kotlin
val error: String = Ok("hello").getErrorOr("world")
// error = "world"
```

---

### [`Either.partitionEithers`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Either.html#v:partitionEithers)

`<V, E> Iterable<Result<V, E>>.partition(): Pair<List<V>, List<E>>`

Partitions an `Iterable` of `Result` into a `Pair` of two `List`s. All the `Ok` elements are extracted, in order, to the first value of the `Pair`. Similarly the `Error` elements are extracted to the second value of the `Pair`.

```kotlin
val pairs: Pair<List<String>, List<String>> = partition(
    Error("c#"),
    Ok("haskell"),
    Error("java"),
    Ok("f#"),
    Error("c"),
    Ok("elm"),
    Error("lua"),
    Ok("clojure"),
    Error("javascript")
)
// pairs.first = [ "haskell", "f#", "elm", "clojure" ]
// pairs.second = [ "c#", "java", "c", "lua", "javascript"]
```

---

### [`Bifunctor.bimap`](https://hackage.haskell.org/package/base-4.10.0.0/docs/Data-Bifunctor.html#v:bimap)

`<V, E, U, F> Result<V, E>.mapEither(success: (V) -> U, failure: (E) -> F): Result<U, F>`

Map over both arguments at the same time.

```kotlin
val result: Result<String, String> = Error("the reckless").mapEither(
    success = { "the wild youth" },
    failure = { "the truth" }
)

// result = Error("the truth")
```