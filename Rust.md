# Rust

Mappings from Rust's [`Result`](https://doc.rust-lang.org/std/result/enum.Result.html) type to `kotlin-result`.

---

### [`Result.is_ok`](https://doc.rust-lang.org/std/result/enum.Result.html#method.is_ok)

Returns `true` if the result is `Ok`.

```kotlin
val result = ok(500)
if (result is Ok) {
    println("Result is ok")
}
```

---

### [`Result.is_err`](https://doc.rust-lang.org/std/result/enum.Result.html#method.is_err)

Returns `true` if the result is `Error`.

```kotlin
val result = err(500)
if (result is Error) {
    println("Result is not ok")
}
```

---

### [`Result.ok`](https://doc.rust-lang.org/std/result/enum.Result.html#method.ok)

`<V, E> Result<V, E>.get(): V?`

Converts from `Result<V, E>` to `V?`.

```kotlin
val value = ok(230).get()
val error = err("example").get()
// value = 230
// error = null
```

---

### [`Result.err`](https://doc.rust-lang.org/std/result/enum.Result.html#method.err)

Converts from `Result<V, E>` to `E?`.

```kotlin
val value = ok(230).getError()
val error = err("example").getError()
// value = null
// error = "example"
```

---

### [`Result.map`](https://doc.rust-lang.org/std/result/enum.Result.html#method.map)

`<V, E, U> Result<V, E>.map(transform: (V) -> U): Result<U, E>`

Maps a `Result<V, E>` to `Result<U, E>` by applying a function to a contained `Ok` value, leaving an `Error` value untouched.

This function can be used to compose the results of two functions.

```kotlin
val value = ok(10).map { it + 20 }.get()
// value = 30
```

---

### [`Result.map_err`](https://doc.rust-lang.org/std/result/enum.Result.html#method.map_err)

`<V, E, F> Result<V, E>.mapError(transform: (E) -> F): Result<V, F>`

Maps a Result<V, E> to Result<V, F> by applying a function to a contained `Error` value, leaving an `Ok` value untouched.

This function can be used to pass through a successful result while handling an error.

```kotlin
val error = ok(55).andThen { err(100) }.mapError { err(500) }.getError()
// error = 500
```

---

### [`Result.iter`](https://doc.rust-lang.org/std/result/enum.Result.html#method.iter)

`<V, E> Result<V, E>.iterator(): Iterator<V>`

Returns an `Iterator` over the possibly contained value.

The iterator yields one value if the result is `Ok`, otherwise throws `NoSuchElementException`.

```kotlin
val iterator = ok("hello").iterator()
// iterator.hasNext() = true
// iterator.next() = "hello"
```

---

### [`Result.iter_mut`](https://doc.rust-lang.org/std/result/enum.Result.html#method.iter_mut)

`<V, E> Result<V, E>.mutableIterator(): MutableIterator<V>`

Returns a `MutableIterator` over the possibly contained value.

The iterator yields one value if the result is `Ok`, otherwise throws `NoSuchElementException`.

```kotlin
val iterator = ok("hello").mutableIterator()
iterator.remove()
// iterator.hasNext() = false
// iterator.next() throws NoSuchElementException
```

---

### [`Result.and`](https://doc.rust-lang.org/std/result/enum.Result.html#method.and)

`<V, E> Result<V, E>.and(result: Result<V, E>): Result<V, E>`

Returns `result` if the result is `Ok`, otherwise returns the `Error` value of `this`.

```kotlin
val error = ok(300).and(err("hello world")).getError()
// error = "hello world"
```

---

### [`Result.and_then`](https://doc.rust-lang.org/std/result/enum.Result.html#method.and_then)

`<V, E, U> Result<V, E>.andThen(transform: (V) -> Result<U, E>): Result<U, E>`

Calls `transform` if the result is `Ok`, otherwise returns the `Error` value of `this`.

This function can be used for control flow based on `Result` values.

```kotlin
val value = ok(20).andThen { ok(it + 30) }.andThen { ok(it + 40) }.get()
// value = 90
```

---

### [`Result.or`](https://doc.rust-lang.org/std/result/enum.Result.html#method.or)

`<V, E> Result<V, E>.or(result: Result<V, E>): Result<V, E>`

Returns `result` if the result is `Error`, otherwise returns the `Ok` value of `self`.

```kotlin
val value = ok(500).or(ok(1000)).get()
// value = 500
```

---

### [`Result.or_else`](https://doc.rust-lang.org/std/result/enum.Result.html#method.or_else)

`<V, E> Result<V, E>.orElse(transform: (E) -> Result<V, E>): Result<V, E>`

Calls `transform` if the result is `Error`, otherwise returns the `Ok` value of `this`.

This function can be used for control flow based on result values.

```kotlin
val value = err(4000).orElse { ok(2000) }.get()
// value = 2000
```

---

### [`Result.unwrap_or`](https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap_or)

`<V, E> Result<V, E>.getOr(default: V): V`

Unwraps a result, yielding the content of an `Ok`. Else, it returns `default`.

```kotlin
val value = err("error").getOr("default")
// value = default
```

---

### [`Result.unwrap_or_else`](https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap_or_else)

`<V, E> Result<V, E>.getOrElse(transform: (E) -> V): V`

Unwraps a result, yielding the content of an `Ok`. If the value is an `Error` then it calls `transform` with its value.

```kotlin
val value = err("hello").getOrElse { "world" }
// value = "world"
```

---

### [`Result.unwrap`](https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap)

`<V, E> Result<V, E>.unwrap(): V`

Unwraps a result, yielding the content of an `Ok`.

Throws an `UnwrapException` if the value is an `Error`, with a message provided by the `Error`'s value.

```kotlin
err(5000).unwrap()
// throws UnwrapException("called Result.wrap on an Error value 5000")
```

---

### [`Result.expect`](https://doc.rust-lang.org/std/result/enum.Result.html#method.expect)

`<V, E> Result<V, E>.expect(message: String): V`

Unwraps a result, yielding the content of an `Ok`.

Throws an `UnwrapException` if the value is an `Error`, with a message including the passed `message`, and the content of the `Error`.

```kotlin
err(1994).expect("the year should be")
// throws UnwrapException("the year should be 1994")
```

---

### [`Result.unwrap_err`](https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap_err)

Unwraps a result, yielding the content of an `Error`.

Throws an `UnwrapException` if the value is an `Ok`, with a custom message provided by the `Ok`'s value.

```kotlin
val error = err("example").unwrapError()
// error = "example"
```

---

### [`Result.expect_err`](https://doc.rust-lang.org/std/result/enum.Result.html#method.expect_err)

`<V, E> Result<V, E>.expectError(message: String): E`

Unwraps a result, yielding the content of an `Error`.

Throws an `UnwrapException` if the value is an `Ok`, with a message including the passed `message`, and the content of the `Ok`.

```kotlin
ok(2010).expectError("the year should be")
// throws UnwrapException("the year should be 2010")
```