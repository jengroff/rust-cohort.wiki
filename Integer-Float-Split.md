# `int` vs `float`: hitting CPython's small-int cache

> 📁 [`src/python_bindings.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/python_bindings.rs): `parse_number_py` in `py_stream`.


`json.loads('{"age": 30}')` returns `{'age': 30}`: a Python `int`. The previous version of the parser returned `{'age': 30.0}` because `JsonValue::Number` was typed `f64`. This was both a correctness bug (diverges from the standard library) and, less obviously, a performance bug for two reasons.

**Speed.** Parsing an integer literal as `i64` is cheap. Parsing the same bytes as `f64` is substantially more work: `str::parse::<f64>()` has to handle sign, integer part, fractional part, exponent, etc. Even when the input *is* an integer, the float parser doesn't know that until it's done parsing.

**Memory.** CPython pre-allocates every integer in the range `[−5, 256]` as a singleton at interpreter startup. `PyLong_FromLong(42)` returns a pointer to an object that already exists. `PyFloat_FromDouble(42.0)`, by contrast, always allocates a fresh `PyFloat`. You can see this directly in a REPL:

```python
>>> id(42) == id(42)
True
>>> id(42.0) == id(42.0)
False
```

Benchmark fixtures with lots of small integer IDs (which is most real-world JSON: user IDs, counts, status codes, indices) end up paying thousands of allocations that could be zero.

The detection is a single boolean:

```rust
fn parse_number_py(&mut self) -> PyResult<Bound<'py, PyAny>> {
    let start = self.position;
    let mut is_float = false;
    while let Some(&b) = self.input.get(self.position) {
        match b {
            b'0'..=b'9' | b'-' | b'+' => self.position += 1,
            b'.' | b'e' | b'E' => { is_float = true; self.position += 1; }
            _ => break,
        }
    }
    let num_str = unsafe {
        std::str::from_utf8_unchecked(&self.input[start..self.position])
    };

    if !is_float {
        // Integer literal: route to i64 → PyInt, hitting the small-int cache
        // for values in [-5, 256].
        if let Ok(n) = num_str.parse::<i64>() {
            return Ok(n.into_pyobject(self.py)?.to_owned().into_any());
        }
        // Overflow: fall through to f64.
    }
    num_str.parse::<f64>()
        .map(|n| PyFloat::new(self.py, n).into_any())
        .map_err(|_| /* InvalidNumber */)
}
```

There's one accepted regression: integers that overflow `i64` (more than 19-ish digits) fall back to `f64`, where `json.loads` would give you a Python bigint. The commit flags this explicitly. Matching CPython's arbitrary-precision int parser from Rust would require either building a bigint by hand or routing through CPython's own `PyLong_FromString`. The trade-off was made consciously.

> **_Side note — Python-expert question:_** what happens for `12345678901234567890`? (Answer: overflows `i64`, falls back to `f64`. That's a mild divergence from `json.loads`, which would return a Python bigint. Trade-off we accepted.)

---

[[← Rust↔Python allocator seam|Rust-Python-Allocator-Seam]] · [[Home]] · [[Cow fast path →|Cow-Str-Fast-Path]]
