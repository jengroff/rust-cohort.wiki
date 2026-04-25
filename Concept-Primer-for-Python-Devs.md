# Concept primer for Python developers

This wiki assumes a few Rust concepts that don't have one-to-one
equivalents in Python. Five sections, ~5 minutes total. If you've
written Rust before, you can skip this. None of it is new to a Rust
programmer.

## 1. Strings, bytes, and UTF-8

Python collapses three Rust types into one. In Python:

```python
s = "hello"          # str, always Unicode, always heap-allocated
b = b"hello"         # bytes, separate type, raw byte buffer
```

In Rust there are three:

```rust
let s: String = String::from("hello");  // owned, growable, UTF-8 validated
let v: &str   = &s;                     // borrowed view, UTF-8 validated
let b: &[u8]  = s.as_bytes();           // borrowed view, raw bytes
```

`String` is like a Python `str` that knows it lives on the heap. `&str`
is a borrowed view of one, closer to a `memoryview` than to a `str`
copy. `&[u8]` is the raw byte buffer underneath, with no UTF-8 promise
attached.

**Why this matters here.** Rust validates UTF-8 once at the boundary
(when a `&str` is constructed), then lets you opt out of revalidation
for the rest of the parse. This codebase tokenizes `&[u8]` directly
because:

- Every JSON structural character (`{`, `}`, `,`, `:`, `"`, digits,
  ASCII whitespace, `t`/`f`/`n`) is ASCII.
- ASCII bytes can never appear inside a multi-byte UTF-8 sequence.
- So slicing on a `"` boundary is *guaranteed* to be a valid char
  boundary, and we can hand the slice to `from_utf8_unchecked` without
  re-checking.

Switching the tokenizer from `Vec<char>` to `&[u8]` saved 4× memory
(each `char` is 4 bytes; each `u8` is 1) and the entire upfront
`.chars().collect()` decode pass.

> See it in: [[Streaming parser|Streaming-Parser]] · [[memchr2 fast path|memchr2-Fast-Path]] · [[Cow fast path|Cow-Str-Fast-Path]] · [[Allocator seam|Rust-Python-Allocator-Seam]]

## 2. Ownership and the visible cost of allocation

In Python, allocations are invisible. The garbage collector handles it.
`"hello" * 1000` allocates somewhere; you don't think about where.

In Rust, every heap allocation is visible in the source. `String::new()`,
`.to_owned()`, `.clone()`, `Vec::with_capacity(n)`. Each one is a
syscall (or a pymalloc arena bump, when called through PyO3). You can
read the perf profile of a function by counting allocations.

Three patterns that recur:

| Pattern | Python analogue | Cost |
|---|---|---|
| `&str` | `memoryview(s)` | free; no allocation |
| `String` (owned) | `str(view)` | one heap allocation |
| `.clone()` on `String` | `copy.copy(s)` | allocation + memcpy |

The whole perf story in this wiki is fundamentally about which of
these three you can get away with. `Cow<'a, str>` exists because
sometimes you want one *or* the other depending on whether escapes
were present in the input.

You'll also see things like `&self` and `&mut self` on methods. They're
borrow-flavor markers: `&self` is read-only, `&mut self` is read-write.
Python's `self` is always `&mut self` in spirit. Rust just makes the
distinction visible so the compiler can stop you from accidentally
mutating something you only meant to read.

A specific Rust idiom worth knowing: `Option<&T>` shows up everywhere
in this codebase. Read it as *"give me a view into the data if the
type is right, otherwise `None`"*. It's the standard way to ask "is
this thing a `Foo`, and if so, can I look at it?"

> See it in: every page, but especially [[mem::replace idiom|mem-replace-in-advance]] · [[Cow fast path|Cow-Str-Fast-Path]] · [[Allocator seam|Rust-Python-Allocator-Seam]]

## 3. Lifetimes in 90 seconds

You'll see things like `&'a [u8]` and `Bound<'py, T>`. The `'a` and
`'py` are **lifetimes**: names for "how long this reference is valid."
They're not runtime values; they're labels the compiler uses to check
that you don't hold a reference longer than the data it points to.

You can ignore the names most of the time. What matters:

- A lifetime parameter on a struct
  (`struct Tokenizer<'a> { input: &'a [u8], ... }`) means *"this struct
  borrows from something; the borrow has the name `'a`, and the struct
  can't outlive whatever owns the data."*
- A lifetime parameter on a PyO3 token (`Bound<'py, T>`) means *"this
  thing is only valid while the GIL is held."*

Python has no direct equivalent. Python keeps things alive via
reference counts at runtime, with the GC as backup. Rust does the same
job at compile time, free at runtime.

> See it in: [[Streaming parser|Streaming-Parser]] (`<'a>` on `Tokenizer`) · [[Allocator seam|Rust-Python-Allocator-Seam]] (`<'py>` on PyO3 types)

## 4. The PyO3 mental model

When Rust code is called from Python through PyO3, three things show
up:

- **`Python<'py>`**: the **GIL token**. Proof that you're holding
  Python's Global Interpreter Lock. You can't touch *any* Python
  object without one. PyO3 hands it to you automatically when Python
  calls your function.
- **`Bound<'py, T>`**: basically `PyObject*` from CPython's C API,
  but with a leash. The `'py` lifetime says "valid while the GIL is
  held"; the borrow checker stops you from accidentally using one
  across a thread or after the GIL is released.
- **`PyAny`**: Python's `object`. The "any Python object" type.
  Specialized types (`PyDict`, `PyList`, `PyString`, `PyFloat`) are
  what you cast into when you need to call `.set_item()` or
  `.append()`.

That's the surface a Python dev cares about. Reference counting, type
conversion, error mapping all happen automatically.

> See it in: [[Allocator seam|Rust-Python-Allocator-Seam]] · [[Cow fast path|Cow-Str-Fast-Path]] · [[int/float split|Integer-Float-Split]]

## 5. What "fast" means at CPU level

Some performance vocabulary that recurs:

- **A memory allocation** (`malloc`, `pymalloc`, `Vec::push` past
  capacity) is on the order of hundreds of nanoseconds to
  microseconds. It's slow because it can involve a syscall, free-list
  traversal, or arena bookkeeping. In a tight loop, allocation
  dominates everything else.
- **A branch misprediction** costs ~10–20 ns. Small, but in a
  per-byte loop scanning a 65 KB document, it adds up.
- **SIMD** (Single Instruction, Multiple Data) lets one CPU
  instruction process 16, 32, or 64 bytes at once. x86 has had it
  since SSE2 in 2001. `memchr` uses SIMD to scan strings at less
  than one cycle per byte instead of one cycle per byte.
- **Cache misses** cost ~100 ns. Walking a `Vec<char>` (4 bytes per
  ASCII char, sparse) causes more cache misses than walking a
  `Vec<u8>` (1 byte per ASCII char, dense).

When the wiki says "X is faster than Y," one of these usually explains
why.

> See it in: [[memchr2 fast path|memchr2-Fast-Path]] (SIMD) · [[Streaming parser|Streaming-Parser]] (cache density, allocation count) · [[Allocator seam|Rust-Python-Allocator-Seam]] (pymalloc vs malloc)

---

## Further reading

- The Rust Book, Ch. 4 (ownership) and Ch. 10.3 (lifetimes): https://doc.rust-lang.org/book/
- CPython's memory allocator: https://docs.python.org/3/c-api/memory.html
- The `memchr` crate's SIMD walkthrough: https://blog.burntsushi.net/memchr/

---

[[Home]] · [[Streaming parser →|Streaming-Parser]]
