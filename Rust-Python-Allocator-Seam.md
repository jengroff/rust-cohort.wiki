# The Rust↔Python allocator seam

> 📁 [`src/python_bindings.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/python_bindings.rs): the `py_stream` module.


> **_Concept refresher — PyO3 `Bound<'py, T>`:_** **`Python<'py>`** is the **GIL token**: proof the function is holding the Python GIL. You can't touch Python objects without one. **`Bound<'py, T>`** is a reference-counted pointer to a Python object that's only valid while the GIL is held (the `'py` lifetime). **`PyAny`** is the "any Python object" type, equivalent to `object` in Python. Python mental model: **`Bound<'py, PyAny>`** is basically a **`PyObject*`** that Rust tracks more carefully.


## The hidden double-pass

Even after the single-pass streaming work, the Python-facing `parse_json` did this:

```rust
fn parse_json<'py>(py: Python<'py>, input: &str) -> PyResult<Bound<'py, PyAny>> {
    let jv: JsonValue = stream::parse(input)?;  // bytes → JsonValue (Rust heap)
    jv.into_pyobject(py)                        // JsonValue → dict (Python heap)
}
```

Parse the input into a `JsonValue` tree allocated in Rust's heap; then recursively walk that tree, constructing equivalent `PyDict`/`PyList`/`PyString`/`PyFloat`/`PyBool`/`PyNone` objects on Python's heap; then drop the Rust tree. Two full traversals, two full sets of allocations, two allocators touched on every allocation.

The second traversal is not doing anything semantically new. It's reading a tree and building a structurally-identical tree in a different heap. From the caller's perspective, the `JsonValue` stage is a completely invisible intermediate: the Python code never sees it. It exists purely because the parser was designed to return `JsonValue` and then the binding layer was designed to convert.

> **_Side note — Python analogue:_** It's like writing `list(map(str, generator))` when you already have a generator and just want a list of strings. You didn't need the intermediate iterator: you could have written the comprehension directly:
> ```python
> result = list(map(str, generator))      # unnecessary intermediate
> result = [str(x) for x in generator]    # direct construction
> ```

## Collapsing both passes

`py_stream::parse` fuses them. Structurally identical to
`crate::stream::StreamParser`: same recursive descent, byte-level
dispatch, and `memchr2` for string bodies — but every `parse_*`
method returns a `Bound<'py, PyAny>` directly:

```rust
fn parse_object(&mut self) -> PyResult<Bound<'py, PyAny>> {
    self.skip_ws();
    let dict = PyDict::new(self.py);    // a real CPython dict, not a Rust map
    if self.peek() == Some(b'}') {
        self.position += 1;
        return Ok(dict.into_any());
    }
    loop {
        self.position += 1;                      // consume opening "
        let key = self.parse_string_slice()?;    // Cow<'a, str>: see below
        let py_key = PyString::new(self.py, key.as_ref());
        // ... consume ":" ...
        let value = self.parse_value()?;         // recursive, returns PyAny
        dict.set_item(py_key, value)?;           // insert directly into Python dict
        // ... consume "," or "}" ...
    }
}
```

No `JsonValue` is ever materialised, and the Rust-side tree entirely drops out of the pipeline. The only
allocator on the hot path is **pymalloc**.

> **_Concept refresher — pymalloc:_** CPython maintains pre-allocated arenas for small (< 256 byte) allocations. A `PyDict` or `PyString` alloc is a pointer bump inside an existing arena, not a syscall. For "many small allocations in a tight loop," pymalloc is dozens of times faster than `malloc` — which is exactly why Instagram and similar shops built their infrastructure around it.


---

[[← Threat-model-aware hashing|FxHashMap-Hash-Selection]] · [[Home]] · [[int/float split →|Integer-Float-Split]]
