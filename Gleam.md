Mappings from Gleam's [`result`](https://hexdocs.pm/gleam_stdlib/gleam/result.html) module and [`list`](https://hexdocs.pm/gleam_stdlib/gleam/list.html) module to `kotlin-result`.

* [result.all](#resultall)
* [result.flatten](#resultflatten)
* [result.is_error](#resultis_error)
* [result.is_ok](#resultis_ok)
* [result.lazy_or](#resultlazy_or)
* [result.lazy_unwrap](#resultlazy_unwrap)
* [result.map](#resultmap)
* [result.map_error](#resultmap_error)
* [result.or](#resultor)
* [result.partition](#resultpartition)
* [result.replace](#resultreplace)
* [result.replace_error](#resultreplace_error)
* [result.try](#resulttry)
* [result.try_recover](#resulttry_recover)
* [result.unwrap](#resultunwrap)
* [result.unwrap_error](#resultunwrap_error)
* [result.values](#resultvalues)
* [list.try_each](#listtry_each)
* [list.try_fold](#listtry_fold)
* [list.try_map](#listtry_map)

---

### [`result.all`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#all)

`<V, E> Iterable<Result<V, E>>.combine(): Result<List<V>, E>`

Combines a list of results into a single result. If all elements are `Ok`, returns `Ok` holding the list of values. If any element is `Err`, returns the first `Err`.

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

---

### [`result.flatten`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#flatten)

`<V, E> Result<Result<V, E>, E>.flatten(): Result<V, E>`

Merges a nested `Result` into a single layer.

```kotlin
val result = Ok(Ok("hello")).flatten()
// result = Ok("hello")

val result = Ok(Err(6)).flatten()
// result = Err(6)

val result = Err(6).flatten()
// result = Err(6)
```

---

### [`result.is_error`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#is_error)

Checks whether the result is an `Err` value.

```kotlin
val result = Err(500)
if (result.isErr) {
    println("Result is an error")
}
```

---

### [`result.is_ok`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#is_ok)

Checks whether the result is an `Ok` value.

```kotlin
val result = Ok(500)
if (result.isOk) {
    println("Result is ok")
}
```

---

### [`result.lazy_or`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#lazy_or)

`<V, E, F> Result<V, E>.orElse(transform: (E) -> Result<V, F>): Result<V, F>`

Returns the first value if it is `Ok`, otherwise evaluates a function for a fallback result.

```kotlin
val result = Ok(1).orElse { Ok(2) }
// result = Ok(1)

val result = Err("error").orElse { Ok(2) }
// result = Ok(2)
```

---

### [`result.lazy_unwrap`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#lazy_unwrap)

`<V, E> Result<V, E>.getOrElse(transform: (E) -> V): V`

Extracts the `Ok` value from a result, or evaluates a function for a fallback value.

```kotlin
val value = Ok(10).getOrElse { 0 }
// value = 10

val value = Err("error").getOrElse { 0 }
// value = 0
```

---

### [`result.map`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#map)

`<V, E, U> Result<V, E>.map(transform: (V) -> U): Result<U, E>`

Updates a value held within the `Ok` of a result by calling a given function on it.

```kotlin
val result = Ok(10).map { it + 20 }
// result = Ok(30)

val result = Err("error").map { it + 20 }
// result = Err("error")
```

---

### [`result.map_error`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#map_error)

`<V, E, F> Result<V, E>.mapError(transform: (E) -> F): Result<V, F>`

Updates a value held within the `Err` of a result by calling a given function on it.

```kotlin
val result = Err(100).mapError { it * 5 }
// result = Err(500)

val result = Ok(100).mapError { it * 5 }
// result = Ok(100)
```

---

### [`result.or`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#or)

`<V, E, F> Result<V, E>.or(result: Result<V, F>): Result<V, F>`

Returns the first value if it is `Ok`, otherwise returns the second value.

```kotlin
val result = Ok(1).or(Ok(2))
// result = Ok(1)

val result = Ok(1).or(Err("error"))
// result = Ok(1)

val result = Err("error").or(Ok(2))
// result = Ok(2)
```

---

### [`result.partition`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#partition)

`<V, E> Iterable<Result<V, E>>.partition(): Pair<List<V>, List<E>>`

Partitions a list of results into a `Pair` of two lists — `Ok` values and `Err` values.

```kotlin
val pairs = partition(
    Ok("one"),
    Err("two"),
    Ok("three"),
    Err("four")
)
// pairs.first = [ "one", "three" ]
// pairs.second = [ "two", "four" ]
```

---

### [`result.replace`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#replace)

`<V, E, U> Result<V, E>.map(transform: (V) -> U): Result<U, E>`

Replaces the `Ok` value with a new value, leaving `Err` unchanged.

```kotlin
val result = Ok(1).map { 2 }
// result = Ok(2)

val result = Err("error").map { 2 }
// result = Err("error")
```

---

### [`result.replace_error`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#replace_error)

`<V, E, F> Result<V, E>.mapError(transform: (E) -> F): Result<V, F>`

Replaces the `Err` value with a new value, leaving `Ok` unchanged.

```kotlin
val result = Err("error").mapError { "new error" }
// result = Err("new error")

val result = Ok(1).mapError { "new error" }
// result = Ok(1)
```

---

### [`result.try`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#try)

`<V, E, U> Result<V, E>.andThen(transform: (V) -> Result<U, E>): Result<U, E>`

Chains together computations that may fail. If the result is `Ok`, the function is applied. If the result is an `Err`, it is returned unchanged.

Also available as `flatMap`.

```kotlin
val result = Ok(1).andThen { Ok(it * 2) }.andThen { Ok(it + 10) }
// result = Ok(12)

val result = Ok(1).andThen { Err("failed") }.andThen { Ok(it + 10) }
// result = Err("failed")
```

---

### [`result.try_recover`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#try_recover)

`<V, E, F> Result<V, E>.orElse(transform: (E) -> Result<V, F>): Result<V, F>`

Calls `transform` if the result is `Err`, otherwise returns the `Ok` value of `this`.

```kotlin
val result = Err("error").orElse { Ok(1) }
// result = Ok(1)

val result = Ok(1).orElse { Ok(2) }
// result = Ok(1)
```

---

### [`result.unwrap`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#unwrap)

`<V, E> Result<V, E>.getOr(default: V): V`

Extracts the `Ok` value from a result, returning a default value if the result is an `Err`.

```kotlin
val value = Ok(10).getOr(0)
// value = 10

val value = Err("error").getOr(0)
// value = 0
```

---

### [`result.unwrap_error`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#unwrap_error)

`<V, E> Result<V, E>.getErrorOr(default: E): E`

Extracts the `Err` value from a result, returning a default value if the result is `Ok`.

```kotlin
val error = Err("error").getErrorOr("default")
// error = "error"

val error = Ok(10).getErrorOr("default")
// error = "default"
```

---

### [`result.values`](https://hexdocs.pm/gleam_stdlib/gleam/result.html#values)

`<V, E> Iterable<Result<V, E>>.filterOk(): List<V>`

Given a list of results, returns only the values inside `Ok`.

```kotlin
val values = listOf(Ok(1), Err("error"), Ok(3)).filterOk()
// values = [ 1, 3 ]
```

---

### [`list.try_each`](https://hexdocs.pm/gleam_stdlib/gleam/list.html#try_each)

`<V, E> Iterable<V>.tryForEach(action: (V) -> Result<*, E>): Result<Unit, E>`

Calls a function for each element, returning early with the first `Err`.

```kotlin
val result = listOf(1, 2, 3).tryForEach { Ok(println(it)) }
// result = Ok(Unit)

val result = listOf(1, 2, 3).tryForEach { if (it > 2) Err("too big") else Ok(Unit) }
// result = Err("too big")
```

---

### [`list.try_fold`](https://hexdocs.pm/gleam_stdlib/gleam/list.html#try_fold)

`<T, R, E> Iterable<T>.tryFold(initial: R, operation: (acc: R, T) -> Result<R, E>): Result<R, E>`

A fold over the elements of a list which can fail early.

```kotlin
val result = listOf(1, 2, 3).tryFold(0) { acc, x -> Ok(acc + x) }
// result = Ok(6)

val result = listOf(1, 2, 3).tryFold(0) { acc, x ->
    if (x > 2) Err("too big") else Ok(acc + x)
}
// result = Err("too big")
```

---

### [`list.try_map`](https://hexdocs.pm/gleam_stdlib/gleam/list.html#try_map)

`<V, E, U> Iterable<V>.tryMap(transform: (V) -> Result<U, E>): Result<List<U>, E>`

Takes a function that returns a `Result` and maps it over a list, returning early with the first `Err`.

```kotlin
val result = listOf(1, 2, 3).tryMap { Ok(it * 2) }
// result = Ok([ 2, 4, 6 ])

val result = listOf(1, 2, 3).tryMap {
    if (it > 2) Err("too big") else Ok(it * 2)
}
// result = Err("too big")
```