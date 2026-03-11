Mappings from Elm's [`Result`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result) and [`Result.Extra`](https://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra) types to `kotlin-result`.

* [Result.map](#resultmap)
* [Result.map2](#resultmap2)
* [Result.map3](#resultmap3)
* [Result.map4](#resultmap4)
* [Result.map5](#resultmap5)
* [Result.andThen](#resultandthen)
* [Result.withDefault](#resultwithdefault)
* [Result.toMaybe](#resulttomaybe)
* [Result.fromMaybe](#resultfrommaybe)
* [Result.mapError](#resultmaperror)
* [Result.Extra.isOk](#resultextraisok)
* [Result.Extra.isErr](#resultextraiserr)
* [Result.Extra.extract](#resultextraextract)
* [Result.Extra.mapBoth](#resultextramapboth)
* [Result.Extra.combine](#resultextracombine)

---

### [`Result.map`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#map)

`<V, E, U> Result<V, E>.map(transform: (V) -> U): Result<U, E>`

Apply a function to a `Result`. If the result is `Ok`, it will be converted. If the result is an `Err`, the same error value will propagate through.

```kotlin
val value = Ok(10).map { it + 20 }.get()
// value = 30
```

---

### [`Result.map2`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#map2)

`<T1, T2, E, V> zip(producer1: () -> Result<T1, E>, producer2: () -> Result<T2, E>, transform: (T1, T2) -> V): Result<V, E>`

Apply a function if both results are `Ok`. If either result is an `Err`, the first `Err` will propagate through.

```kotlin
val result = zip(
    { Ok(10) },
    { Ok(20) },
) { a, b -> a + b }
// result = Ok(30)
```

---

### [`Result.map3`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#map3)

`<T1, T2, T3, E, V> zip(producer1: () -> Result<T1, E>, producer2: () -> Result<T2, E>, producer3: () -> Result<T3, E>, transform: (T1, T2, T3) -> V): Result<V, E>`

Apply a function if all three results are `Ok`. If any result is an `Err`, the first `Err` will propagate through.

```kotlin
val result = zip(
    { Ok(10) },
    { Ok(20) },
    { Ok(30) },
) { a, b, c -> a + b + c }
// result = Ok(60)
```

---

### [`Result.map4`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#map4)

`<T1, T2, T3, T4, E, V> zip(producer1: () -> Result<T1, E>, producer2: () -> Result<T2, E>, producer3: () -> Result<T3, E>, producer4: () -> Result<T4, E>, transform: (T1, T2, T3, T4) -> V): Result<V, E>`

Apply a function if all four results are `Ok`. If any result is an `Err`, the first `Err` will propagate through.

```kotlin
val result = zip(
    { Ok(10) },
    { Ok(20) },
    { Ok(30) },
    { Ok(40) },
) { a, b, c, d -> a + b + c + d }
// result = Ok(100)
```

---

### [`Result.map5`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#map5)

`<T1, T2, T3, T4, T5, E, V> zip(producer1: () -> Result<T1, E>, producer2: () -> Result<T2, E>, producer3: () -> Result<T3, E>, producer4: () -> Result<T4, E>, producer5: () -> Result<T5, E>, transform: (T1, T2, T3, T4, T5) -> V): Result<V, E>`

Apply a function if all five results are `Ok`. If any result is an `Err`, the first `Err` will propagate through.

```kotlin
val result = zip(
    { Ok(10) },
    { Ok(20) },
    { Ok(30) },
    { Ok(40) },
    { Ok(50) },
) { a, b, c, d, e -> a + b + c + d + e }
// result = Ok(150)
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

If the result is `Ok` return the value, but if the result is an `Err` then return a given default value.

```kotlin
val value = Err("error").getOr("default")
// value = default
```

---

### [`Result.toMaybe`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#toMaybe)

`<V, E> Result<V, E>.get(): V?`

If the result is `Ok` return the value, but if the result is an `Err` then return `null`.

```kotlin
val value = Ok(230).get()
val error = Err("example").get()
// value = 230
// error = null
```

---

### [`Result.fromMaybe`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#fromMaybe)

`<V, E> V?.toResultOr(error: () -> E): Result<V, E>`

Convert a nullable value to a `Result`, using the given error value if `null`.

```kotlin
val result = "hello".toResultOr { "was null" }
// result = Ok("hello")

val result = null.toResultOr { "was null" }
// result = Err("was null")
```

---

### [`Result.mapError`](http://package.elm-lang.org/packages/elm-lang/core/latest/Result#mapError)

`<V, E, F> Result<V, E>.mapError(transform: (E) -> F): Result<V, F>`

Transform an `Err` value.

```kotlin
val error = Ok(55).andThen { Err(100) }.mapError { Err(500) }.getError()
// error = 500
```

---

### [`Result.Extra.isOk`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#isOk)

Check whether the result is `Ok` without unwrapping it.

```kotlin
val result = Ok(500)
if (result.isOk) {
    println("Result is ok")
}
```

---

### [`Result.Extra.isErr`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#isErr)

Check whether the result is `Err` without unwrapping it.

```kotlin
val result = Err(500)
if (result.isErr) {
    println("Result is not ok")
}
```

---

### [`Result.Extra.extract`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#extract)

`<V, E> Result<V, E>.getOrElse(transform: (E) -> V): V`

Turn a `Result<V, E>` to a `V`, by applying the conversion function specified to the `E`.

```kotlin
val value = Err("hello").getOrElse { "world" }
// value = "world"
```

---

### [`Result.Extra.mapBoth`](http://package.elm-lang.org/packages/circuithub/elm-result-extra/1.4.0/Result-Extra#mapBoth)

`<V, E, U> Result<V, E>.mapBoth(success: (V) -> U, failure: (E) -> U): U`

Convert a `Result<V, E>` to a `U` by applying either a function if the `Result` is an `Err` or a function if the `Result` is `Ok`. Both of these functions must return the same type.

```kotlin
val value: String = Ok("he").mapBoth(
    success = { "$it succeeded" },
    failure = { "$it failed" }
)
// value = "he succeeded"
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

val error = combine(
    Ok(20),
    Err(40),
    Ok(60)
)
// error = Err(40)
```