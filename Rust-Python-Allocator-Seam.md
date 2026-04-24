# 1. The Rust↔Python allocator seam

*memory (speed flows from it)*

« [[Home]] · Next: [[2. Cow fast path →|Cow-Str-Fast-Path]]

> 📁 `src/python_bindings.rs`: the `py_stream` module.

## The anti-pattern

Even after the single-pass streaming work, the Python-facing
`parse_json` did this:

```rust
fn parse_json<'py>(py: Python<'py>, input: &str) -> PyResult<Bound<'py, PyAny>> {
    let jv: JsonValue = stream::parse(input)?;  // bytes → JsonValue (Rust heap)
    jv.into_pyobject(py)                        // JsonValue → dict (Python heap)
}
```

Parse the input into a `JsonValue` tree allocated in Rust's heap; then
recursively walk that tree, constructing equivalent
`PyDict`/`PyList`/`PyString`/`PyFloat`/`PyBool`/`PyNone` objects on
Python's heap; then drop the Rust tree. Two full traversals, two full
sets of allocations, two allocators touched on every allocation.

The second traversal is not doing anything semantically new. It's
reading a tree and building a structurally-identical tree in a different
heap. From the caller's perspective, the `JsonValue` stage is a
completely invisible intermediate: the Python code never sees it. It
exists purely because the parser was designed to return `JsonValue`
and then the binding layer was designed to convert.

The Python-side analogue: `list(map(str, generator))` when you already
have a generator and just want a list of strings. You didn't need the
intermediate iterator: you could have written the comprehension
directly:

```python
result = list(map(str, generator))      # unnecessary intermediate
result = [str(x) for x in generator]    # direct construction
```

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

No `JsonValue` is ever materialised, and the Rust-side tree entirely
drops out of the pipeline.

## pymalloc vs glibc malloc

CPython has its own allocator, **pymalloc**, tuned specifically for
"many small, short-lived allocations." Python object allocation (dicts,
lists, strings under a size threshold) goes through pymalloc by
default. Pymalloc maintains pre-allocated memory arenas that get carved
into fixed-size blocks for small objects; allocating a new `PyDict` is
effectively a bump in an existing arena, not a syscall, not a free-list
traversal, not a coalescing check. Deallocation is equally cheap. It's
an allocator designed for the exact shape of workload that a JSON
parser produces.

**glibc malloc** is a general-purpose allocator. It has to handle
allocations of any size, coalesce freed blocks, defend against
fragmentation, and cooperate with threading. It's excellent for general
use. But on a workload of thousands of 50-byte allocations in a tight
loop, pymalloc is materially faster, often by a factor of several.

The previous pipeline touched both. Every `JsonValue::Text(String)`
went through glibc malloc (Rust's default allocator on Linux is the
system allocator); every subsequent `PyString` in the conversion pass
went through pymalloc. The direct builder eliminates the glibc side
entirely: the only allocator on the hot path is now pymalloc, operating
on the allocation pattern it was designed for.

---

« [[Home]] · Next: [[2. Cow fast path →|Cow-Str-Fast-Path]]
