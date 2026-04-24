## `Cow<'a, str>` on the string fast path

> 📁 `src/python_bindings.rs`: `parse_string_slice` in `py_stream`.


When the fast path returns a `Cow::Borrowed`, `PyString::new(py, key.as_ref())` copies those bytes directly from the input buffer into a freshly-allocated Python string. No Rust-side `String` is allocated along the way. The older `crate::stream::parse_string_body` returned an owned `String`, which meant every clean string paid for a Rust allocation even though the final result was a copy into Python's heap.

The `Cow` return type lets the fast path skip that Rust-side `String` entirely: the only copy of the bytes is the one that ends up inside the `PyString`. The slow path still has to build a Rust `String`, but escapes are rare enough that the `Cow::Owned` case is the exception. 

```rust
/// Returns the string contents. Fast path (no escapes) borrows from the
/// original input slice; slow path allocates a new String.
fn parse_string_slice(&mut self) -> PyResult<std::borrow::Cow<'a, str>> {
    let start = self.position;
    let bytes = self.input;
    match memchr2(b'"', b'\\', &bytes[self.position..]) {
        Some(offset) => {
            let end = self.position + offset;
            if bytes[end] == b'"' {
                // Fast path: no Rust-side String. The bytes get copied
                // directly from the input buffer into the PyString.
                let s = unsafe { std::str::from_utf8_unchecked(&bytes[start..end]) };
                self.position = end + 1;
                Ok(std::borrow::Cow::Borrowed(s))
            } else {
                // Slow path: escapes need somewhere to assemble into.
                self.position = end;
                Ok(std::borrow::Cow::Owned(self.parse_string_with_escapes(start)?))
            }
        }
        None => Err(/* unclosed */),
    }
}
```

The `Cow` return type lets the fast path skip that Rust-side `String`
entirely: the only copy of the bytes is the one that ends up inside the
`PyString`. The slow path still has to build a Rust `String`, but
escapes are rare enough that the `Cow::Owned` case is the exception.

---

