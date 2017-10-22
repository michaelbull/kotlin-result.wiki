Mappings from Elm's [`Result`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result) type to `kotlin-result`.

---

### [`Result.map`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#map)

`<V, E, U> Result<V, E>.map(transform: (V) -> U): Result<U, E>`

Apply a function to a `Result`. If the result is `Ok`, it will be converted. If the result is an `Error`, the same error value will propagate through.

```kotlin
val value = Ok(10).map { it + 20 }.get()
// value = 30
```

---

### [`Result.andThen`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#andThen)

`<V, E, U> Result<V, E>.andThen(transform: (V) -> Result<U, E>): Result<U, E>`

Chain together a sequence of computations that may fail.

```kotlin
val value = Ok(20).andThen { Ok(it + 30) }.andThen { Ok(it + 40) }.get()
// value = 90
```

---

### [`Result.withDefault`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#withDefault)

`<V, E> Result<V, E>.getOr(default: V): V`

If the result is `Ok` return the value, but if the result is an `Error` then return a given default value.

```kotlin
val value = Error("error").getOr("default")
// value = default
```

---

### [`Result.toMaybe`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#toMaybe)

`<V, E> Result<V, E>.get(): V?`

If the result is `Ok` return the value, but if the result is an `Error` then return `null`.

```kotlin
val value = Ok(230).get()
val error = Error("example").get()
// value = 230
// error = null
```

---

### [`Result.mapError`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#mapError)

`<V, E, F> Result<V, E>.mapError(transform: (E) -> F): Result<V, F>`

Transform an `Err` value.

```kotlin
val error = Ok(55).andThen { Error(100) }.mapError { Error(500) }.getError()
// error = 500
```

---

### [`Result.Extra.isOk`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#isOk)

Check whether the result is `Ok` without unwrapping it.

```kotlin
val result = Ok(500)
if (result is Ok) {
    println("Result is ok")
}
```

---

### [`Result.Extra.isErr`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#isErr)

Check whether the result is `Error` without unwrapping it.

```kotlin
val result = Error(500)
if (result is Error) {
    println("Result is not ok")
}
```

---

### [`Result.Extra.extract`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#extract)

`<V, E> Result<V, E>.getOrElse(transform: (E) -> V): V`

Turn a `Result<V, E>` to a `V`, by applying the conversion function specified to the `E`.

```kotlin
val value = Error("hello").getOrElse { "world" }
// value = "world"
```

---

### [`Result.Extra.mapBoth`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#mapBoth)

`<V, E, U> Result<V, E>.mapBoth(success: (V) -> U, failure: (E) -> U): U`

Convert a `Result<V, E>` to a `U` by applying either a function if the `Result` is an `Error` or a function if the `Result` is `Ok`. Both of these functions must return the same type.

```kotlin
val value: String = Ok("he").mapBoth(
    success = { "$it succeeded" },
    failure = { "$it failed" }
)
// value = "he succeeded"
```

---

### [`Result.Extra.withDefault`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#withDefault)

`<V, E> Result<V, E>.getOr(default: V): V`

Returns a `Result`'s value if the `Result` is an `Ok`, or the given default value if the `Result` is an `Error`.

```kotlin
val value: String = Error("error").getOr("default")
// value = "default"
```

---

### [`Result.Extra.combine`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#combine)

`<V, E> Iterable<Result<V, E>>.combine(): Result<List<V>, E>`

Combine an `Iterable` of `Result`s into a single `Result` (holding a `List`).

```kotlin
val values = combine(
    Ok(20),
    Ok(40),
    Ok(60)
).get()
// values = [ 20, 40, 60 ]
```