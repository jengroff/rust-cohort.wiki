# Residual concerns

« [[← Supporting changes|Supporting-Changes]] · [[Home]] · Next: [[Verify empirically →|Verify-Empirically]]

The `unsafe` usage has grown. `from_utf8_unchecked` and
`String::from_utf8_unchecked` now appear in `src/tokenizer.rs`,
`src/stream.rs`, and `src/python_bindings.rs`'s `py_stream` module.
Every call site has a SAFETY comment that correctly identifies the
UTF-8-input-plus-ASCII-boundary invariant, so none of them are
individually wrong. But the invariant is now restated in three places,
and a future change to how input enters the parser could subtly
invalidate one of them without obviously invalidating the others.

A small helper would consolidate the surface area without costing
anything at runtime:

```rust
/// SAFETY wrapper: callers must pass a slice that starts and ends on a
/// valid char boundary of the original &str. All three current call sites
/// do this by slicing on ASCII bytes (", \, digits).
#[inline]
fn str_from_bytes(bytes: &[u8]) -> &str {
    unsafe { std::str::from_utf8_unchecked(bytes) }
}
```

Not urgent; worth a cleanup pass the next time this code is touched.

---

« [[← Supporting changes|Supporting-Changes]] · [[Home]] · Next: [[Verify empirically →|Verify-Empirically]]
