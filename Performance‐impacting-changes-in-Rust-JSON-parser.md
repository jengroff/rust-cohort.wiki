# Performance-impacting changes in Rust JSON parser


> Five themes account for essentially all of the delta: baseline instrumentation, allocation hygiene, single-pass streaming, a direct Rust→Python builder, and benchmark methodology. 

**Contents**

1. [The Rust↔Python allocator seam](#1-the-rustpython-allocator-seam--memory-speed-flows-from-it): *memory (speed flows from it)*
2. [`Cow<'a, str>` on the string fast path](#2-cowa-str-on-the-string-fast-path--memory): *memory*
3. [Integer/float split and the small-int cache](#3-integerfloat-split-and-the-small-int-cache--memory--speed): *memory + speed*
4. [Threat-model-aware hash selection](#4-threat-model-aware-hash-selection-fxhashmap--speed): *speed*
5. [`memchr2` as a force multiplier](#5-memchr2-as-a-force-multiplier-for-a-prior-design-choice--speed): *speed*
6. [`std::mem::replace` in `advance()`](#6-stdmemreplace-in-advance--memory): *memory*



---

## What changed, in numbers

**Before**: week-5 PyO3 extension, original benchmark with C-accelerated simplejson and int-only fixtures:

| Input         | Rust vs `json` (C)  |
| :------------ | :------------------ |
| Small · 25 B  | 1.49× faster        |
| Medium · 3 KB | **3.5× slower**     |
| Large · 66 KB | **2.2× slower**     |

**After**: diversified fixtures with floats/bools/nested address, simplejson monkey-patched to pure-Python:

| Input          | Size      | Rust vs `json` (C) | Rust vs `simplejson` (pure-Python) |
| :------------- | :-------- | :----------------- | :--------------------------------- |
| Small          | 109 B     | 3.36× faster       | 13.99× faster                      |
| Medium         | 11 KB     | 1.40× faster       | 13.27× faster                      |
| Large          | 118 KB    | 1.48× faster       | 15.71× faster                      |
| XLarge         | 548 KB    | 1.15× faster       | 9.13× faster                       |
| Deeply nested  | 228 deep  | 1.19× faster       | 21.78× faster                      |

What follows orders those decisions by the rather subjective criterion of how interesting they are.

---

## 1. The Rust↔Python allocator seam

> 📁 `src/python_bindings.rs`: the `py_stream` module.


### The anti-pattern

Even after the single-pass streaming work, the Python-facing `parse_json` did this:

```rust
fn parse_json<'py>(py: Python<'py>, input: &str) -> PyResult<Bound<'py, PyAny>> {
    let jv: JsonValue = stream::parse(input)?;  // bytes → JsonValue (Rust heap)
    jv.into_pyobject(py)                        // JsonValue → dict (Python heap)
}
```

Parse the input into a `JsonValue` tree allocated in Rust's heap; then recursively walk that tree, constructing equivalent `PyDict`/`PyList`/`PyString`/`PyFloat`/`PyBool`/`PyNone` objects on Python's heap; then drop the Rust tree. Two full traversals, two full sets of allocations, two allocators touched on every allocation.

The second traversal is not doing anything semantically new. It's reading a tree and building a structurally-identical tree in a different heap. From the caller's perspective, the `JsonValue` stage is a completely invisible intermediate: the Python code never sees it. It exists purely because the parser was designed to return `JsonValue` and then the binding layer was designed to convert.

The Python-side analogue: `list(map(str, generator))` when you already have a generator and just want a list of strings. You didn't need the intermediate iterator: you could have written the comprehension directly:

```python
result = list(map(str, generator))      # unnecessary intermediate
result = [str(x) for x in generator]    # direct construction
```

### Collapsing both passes

`py_stream::parse` fuses them. Structurally identical to `crate::stream::StreamParser`: same recursive descent, byte-level dispatch, and `memchr2` for string bodies: but every `parse_*` method returns a `Bound<'py, PyAny>` directly:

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

No `JsonValue` is ever materialised, and the Rust-side tree entirely drops out of the pipeline.

### pymalloc vs glibc malloc

CPython has its own allocator, pymalloc, tuned specifically for "many small, short-lived allocations." Python object allocation (dicts, lists, strings under a size threshold) goes through pymalloc by default. Pymalloc maintains pre-allocated memory arenas that get carved into fixed-size blocks for small objects; allocating a new `PyDict` is effectively a bump in an existing arena, not a syscall, not a free-list traversal, not a coalescing check. Deallocation is equally cheap. It's an allocator designed for the exact shape of workload that a JSON parser produces.

glibc malloc is a general-purpose allocator. It has to handle allocations of any size, coalesce freed blocks, defend against fragmentation, and cooperate with threading. It's excellent for general use. But on a workload of thousands of 50-byte allocations in a tight loop, pymalloc is materially faster, often by a factor of several.

The previous pipeline touched both. Every `JsonValue::Text(String)` went through glibc malloc (Rust's default allocator on Linux is the system allocator); every subsequent `PyString` in the conversion pass went through pymalloc. The direct builder eliminates the glibc side entirely: the only allocator on the hot path is now pymalloc, operating on the allocation pattern it was designed for.


## 2. `Cow<'a, str>` on the string fast path

> 📁 `src/python_bindings.rs`: `parse_string_slice` in `py_stream`.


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

When the fast path returns a `Cow::Borrowed`, `PyString::new(py, key.as_ref())` copies those bytes directly from the input buffer into a freshly-allocated Python string. No Rust-side `String` is allocated along the way. The older `crate::stream::parse_string_body` returned an owned `String`, which meant every clean string paid for a Rust allocation even though the final result was a copy into Python's heap.

The `Cow` return type lets the fast path skip that Rust-side `String` entirely: the only copy of the bytes is the one that ends up inside the `PyString`. The slow path still has to build a Rust `String`, but escapes are rare enough that the `Cow::Owned` case is the exception. 


## 3. Integer/float split and the small-int cache

> 📁 `src/python_bindings.rs`: `parse_number_py` in `py_stream`.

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

## 4. Threat-model-aware hash selection (FxHashMap)

> 📁 `src/value.rs`: the `JsonObject` type alias; used throughout `src/parser.rs` and `src/stream.rs`.

SipHash is a cryptographic-grade PRF designed to defend against hash-flooding attacks. For a JSON parser called from trusted application code, that threat model doesn't apply. The keys are whatever the application already decided to parse; there's no adversary inserting deliberate collisions because the application controls what gets passed to the parser. Paying for cryptographic hash strength on every `insert` buys nothing in this setting.

```rust
use rustc_hash::FxHashMap;

// One-line type alias. All call sites that used std HashMap continue to work;
// the parser's object inserts are now FxHash rather than SipHash.
pub type JsonObject = FxHashMap<String, JsonValue>;

pub enum JsonValue {
    Null,
    Boolean(bool),
    Number(f64),
    Text(String),
    Array(Vec<JsonValue>),
    Object(JsonObject),
}
```

FxHash is a simple Wang-style multiplicative hash. For the short keys typical of JSON objects (5–20 characters) the speedup is on hash computation alone is significant.


## 5. `memchr2` as a force multiplier for a prior design choice

> 📁 `src/stream.rs` and `src/python_bindings.rs` (both call `memchr2` on string bodies); `src/tokenizer.rs` (the earlier escape-free fast-path scaffold).

The inner loop over a string body: scan until `"` or `\`: is the hottest (lol) piece of code in any JSON parser, because strings dominate JSON payloads by byte count. Escape-free strings in particular are a long run of uninteresting bytes the parser just needs to pass through. A scalar loop checks each byte with a compare-and-branch, which modern CPUs pipeline well but still execute one byte per cycle at best.

`memchr::memchr2` uses SIMD to compare 16 or 32 bytes at a time against a pair of target bytes:

```rust
use memchr::memchr2;

fn parse_string_body(&mut self) -> Result<String, JsonError> {
    let start = self.position;
    let bytes = self.input;

    match memchr2(b'"', b'\\', &bytes[self.position..]) {
        Some(offset) => {
            let end = self.position + offset;
            if bytes[end] == b'"' {
                // Fast path: no escapes. One SIMD scan + one allocation.
                let s = unsafe {
                    std::str::from_utf8_unchecked(&bytes[start..end])
                }.to_owned();
                self.position = end + 1;
                Ok(s)
            } else {
                // Hit `\`: fall into escape handling.
                self.position = end;
                self.parse_string_with_escapes(start)
            }
        }
        None => Err(/* unclosed string */),
    }
}
```

Also, SIMD dispatch in `memchr` is *runtime*, so the crate works on any x86-64 binary without the caller thinking about `target-cpu` flags.

### Why the earlier escape-free fast path matters here

`memchr2` is the headline, but it only works because earlier allocation-hygiene work in the tokenizer had already established "scan the string body as a contiguous byte region looking for `"` or `\`" as the fast-path shape:

```rust
fn tokenize_string(&mut self) -> Result<Token, JsonError> {
    self.advance(); // skip opening "
    let content_start = self.position;

    // Fast path: look for closing " or escape \
    let mut i = content_start;
    while i < self.input.len() {
        match self.input[i] {
            b'"' => {
                // No escapes encountered: slice straight into a String
                let bytes = &self.input[content_start..i];
                self.position = i + 1;
                let s = unsafe { std::str::from_utf8_unchecked(bytes) }.to_string();
                return Ok(Token::String(s));
            }
            b'\\' => break,       // escape found: fall into slow path
            _     => i += 1,
        }
    }
    // Slow path: pre-fill buffer with the clean prefix already scanned…
}
```

Without a contiguous span structured that way, there's no single slice to feed to `memchr2`. The combined effect across the two commits is larger than either in isolation: one commit establishes the shape of the fast path, the next turns the scan inside that shape from scalar to SIMD. Two details in that earlier fast path matter beyond the obvious "exit on `"`": the `from_utf8_unchecked` has a load-bearing safety argument (the input came in as `&str`, `"` is ASCII, ASCII bytes never land inside multi-byte UTF-8 sequences, so the slice boundary is a valid char boundary), and the slow path pre-extends its buffer with the clean prefix already scanned before processing escapes: so even an escape-containing string doesn't re-scan the bytes it already walked past.

This is the single highest-leverage line-level change in the range: one function call, order-of-magnitude effect on the hottest loop: combined with the architectural decision that set it up.

## 6. `std::mem::replace` in `advance()`: memory

> 📁 `src/parser.rs`: the two-pass `advance()`.

The old code did `self.tokens[i].clone()` to hand a token to the parser. For structural tokens (`LeftBrace`, `Comma`, etc.) this is free: they're unit variants with no heap data. For `Token::String(String)` it's a full heap clone per read. On a 65 KB document that's thousands of `String` clones whose only purpose is to satisfy Rust's ownership rules: the `Vec<Token>` "owns" every token, and handing one to the parser without cloning would require draining the vec or holding a mutable borrow across the consumer.

**Before:**

```rust
fn advance(&mut self) -> Option<Token> {
    let tok = self.tokens.get(self.position).cloned(); // clones String every time
    if tok.is_some() {
        self.position += 1;
    }
    tok
}
```

**After:**

```rust
fn advance(&mut self) -> Option<Token> {
    if self.position >= self.tokens.len() {
        return None;
    }
    // swap the real token out, leaving a cheap sentinel in its place
    let tok = std::mem::replace(&mut self.tokens[self.position], Token::Null);
    self.position += 1;
    Some(tok)
}
```

`std::mem::replace(&mut self.tokens[i], Token::Null)` sidesteps the clone by swapping the real token *out* of the vec and putting a sentinel in its place. The vec still owns valid `Token`s: they're just `Null`s now: and the real token's heap data gets handed to the parser with no copy. This is exactly the mechanism behind `Option::take` in the standard library (`Option::take` is literally `mem::replace(self, None)`); recognising the pattern is what matters. It's the kind of ownership-aware trick that a C programmer can't do (no moves), a Python programmer doesn't need (reference semantics), and a Rust programmer has to explicitly reach for because `.clone()` is the path of least resistance.

Small change, disproportionate effect on any document with many string tokens: and a nice showcase of a Rust ownership idiom that doesn't have direct analogues in C or Python.

## 7. Keeping the classroom parser alive next to the streaming one: architecture

> 📁 `src/parser.rs` + `src/tokenizer.rs` (preserved two-pass pedagogical path), `src/stream.rs` (streaming rewrite), `src/lib.rs` (top-level entrypoint that delegates).

The streaming rewrite replaced a textbook lexer/parser split (a `Tokenizer` producing a `Vec<Token>`, then a `JsonParser` consuming it) with a single recursive-descent pass that dispatches directly on the next byte: no `Token` is ever constructed. The old design is *pedagogically* clean (it's how compilers courses teach lexing and parsing) but a bad fit for JSON specifically, because on a 65 KB document the tokenizer produces thousands of `Token::String(String)` allocations before the parser has glanced at a single byte of structure, most of which are immediately consumed and dropped, plus an enum-discriminant-plus-payload overhead per token, plus no cache locality.

The old dispatcher pulled pre-built tokens off a vec:

```rust
fn parse_value(&mut self) -> Result<JsonValue, JsonError> {
    let token = self.advance().ok_or(/* unexpected EOF */)?;
    match token {
        Token::Null        => Ok(JsonValue::Null),
        Token::Boolean(b)  => Ok(JsonValue::Boolean(b)),
        Token::Number(n)   => Ok(JsonValue::Number(n)),
        Token::String(s)   => Ok(JsonValue::Text(s)),
        Token::LeftBracket => self.parse_array(),
        Token::LeftBrace   => self.parse_object(),
        // ...
    }
}
```

The new one in `src/stream.rs` dispatches on the raw next byte, same recursive-descent shape, completely different allocation profile:

```rust
fn parse_value(&mut self) -> Result<JsonValue, JsonError> {
    match self.peek() {
        Some(b'{') => { self.position += 1; self.parse_object() }
        Some(b'[') => { self.position += 1; self.parse_array()  }
        Some(b'"') => { self.position += 1;
                        Ok(JsonValue::Text(self.parse_string_body()?)) }
        Some(b't') => { self.expect_keyword(b"true")?;
                        Ok(JsonValue::Boolean(true)) }
        // … etc
    }
}
```

What makes the commit *tasteful* rather than just effective: and what puts it on this list: is that the old two-pass implementation **isn't deleted**. It's preserved as `crate::parser`, the top-level `parse_json` delegates to `stream::parse`, and the classroom exposition stays intact. The decision to keep the pedagogical path alive next to the fast path is explicit: the lexer/parser split is still the right way to *teach* parsing, it's just not the right way to *ship* a JSON parser.

Most rewrites face a binary choice between "delete the old thing" and "fork the codebase"; this one found a third option that let both serve their respective audiences inside a single crate with a single entrypoint. That's a distinction most optimisation rewrites don't bother making.

## 8. Fixing the benchmark to be less flattering: methodology

> 📁 `python/rust_json_parser/__main__.py`: the simplejson pure-Python patch and the diversified fixtures.

The performance-relevant content in this commit is what it *fixes* about the measurement setup, not new code on the hot path.

### Forcing simplejson into pure-Python mode

The `simplejson` package on PyPI ships a C accelerator called `_speedups`: a native extension module that `simplejson.loads` automatically detects and uses when available. Out-of-the-box, `simplejson.loads` is, effectively, a second C parser. Benchmarking "our Rust parser vs. Python's `json` vs. `simplejson`" as a three-column comparison without disabling `_speedups` is actually "Rust vs. C (stdlib) vs. C (third-party)": which is not what the week-6 exercise is about.

The fix monkey-patches `py_make_scanner` and `py_scanstring` onto a fresh `JSONDecoder` instance before running the benchmark:

```python
import simplejson
from simplejson.decoder import JSONDecoder, py_make_scanner
from simplejson.scanner import py_scanstring

def force_pure_python_simplejson():
    decoder = JSONDecoder()
    decoder.parse_string = py_scanstring
    decoder.scan_once = py_make_scanner(decoder)
    return decoder.decode
```

Those are the two functions `_speedups` overrides; overriding them back to their pure-Python implementations forces `simplejson.loads` to execute its Python code path. The simplejson column now measures what it claims to: a pure-Python JSON parser, as a reference for how a competent implementation *in Python* performs.

This kind of fix is dull to write and easy to skip. It's also the difference between a benchmark that means what it says and a benchmark that everyone quotes wrong for years.

### Fixture diversification

The original fixtures were very kind to this parser. Records were mostly small integer IDs and short strings: the exact shapes that the direct-builder optimisations were tuned for (small-int cache, `memchr2` on escape-free strings, the `Cow<'a, str>` fast path on clean keys). A benchmark composed entirely of those paths is going to report numbers well above what any realistic workload will actually see, because real JSON contains floats, booleans, nested objects, and occasional longer/escaped strings that route to the slower paths.

The commit adds per-record floats, booleans, and a nested `address` sub-object across all size tiers, plus an XLarge (~500 KB) case and a 228-deep nesting case. The diversification exercises the slow-path float parse, the `PyBool`/`PyNone` branches in `parse_value`, and the nested `parse_object` recursion. The result is a smaller headline multiplier: Medium drops from an earlier claim of ~1.65× to ~1.40×, though part of that is the Medium fixture growing from ~3 KB to ~11 KB rather than a pure methodological correction: but the smaller number is the *honest* number.

Worth naming explicitly: it's conservative in the uncommon direction. Most benchmark iterations go in the direction of "how can we get a bigger number" (more iterations, more cache-friendly inputs, tighter timing loops). Going in the direction of "what inputs make our code look worst, let's include those" is the opposite reflex and is the sign of someone actually trying to measure rather than advocate.

---

## Supporting changes that didn't make the interesting list

These are the work-horse items in the commit range. Each matters; none of them is the thing a reader should remember.

**`Vec<char>` → `&[u8]` in the tokenizer** *(memory · `src/tokenizer.rs`)*
The old tokenizer eagerly UTF-8-decoded the entire input into a `Vec<char>` (4 bytes per ASCII byte) before doing anything. Switching to `&[u8]` is O(1): `input.as_bytes()` on a `&str` is the same memory reinterpreted: and the tokenizer now borrows from the caller's buffer (the `'a` lifetime is what lets it compile without copying). This is the architectural prerequisite for every byte-level optimisation that follows: `memchr2` (#5), the `mem::replace` trick over `Token::String` (#6), and the direct Rust→Python byte copy (#1 and #2) all assume the parser is walking a byte slice.

**Release profile tuning** *(speed · `Cargo.toml`)*
`lto = "fat"` and `codegen-units = 1` in `Cargo.toml`. LTO lets the optimiser see across crate boundaries at link time, which matters because `memchr2` and `FxHashMap` live in other crates and their hot functions want to inline into the parser's hot loop. `codegen-units = 1` removes the intra-crate boundary too. Combined effect: 5–15% on hot code, no source changes required.

**Baseline instrumentation** *(`src/python_bindings.rs` + `python/rust_json_parser/__main__.py`)*
Exposed `benchmark_performance` through PyO3 and wired up `simplejson` as a reference. No optimisation in this commit; its role is measurement. None of the later wins could have been quantified without it.

---

## Residual concerns

The `unsafe` usage has grown. `from_utf8_unchecked` and `String::from_utf8_unchecked` now appear in `src/tokenizer.rs`, `src/stream.rs`, and `src/python_bindings.rs`'s `py_stream` module. Every call site has a SAFETY comment that correctly identifies the UTF-8-input-plus-ASCII-boundary invariant, so none of them are individually wrong. But the invariant is now restated in three places, and a future change to how input enters the parser could subtly invalidate one of them without obviously invalidating the others. A small helper would consolidate the surface area without costing anything at runtime:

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

## How to verify the claims empirically

The analysis above is causal: "X helps because of Y." Useful checks to confirm the causal chain on your own hardware:

**Noise floor.** Run `benchmark_performance` three times on the same machine. The run-to-run variance sets a lower bound on the size of a speedup claim that's meaningful.

**FxHashMap contribution** *(§4)*. Swap `pub type JsonObject = FxHashMap<...>` back to `pub type JsonObject = std::collections::HashMap<...>` and re-benchmark. The gap you measure is the SipHash vs. FxHash cost at current object sizes: worth knowing when deciding whether a future change to the threat model would be expensive to revert.

**`memchr2` fast-path contribution** *(§5)*. Take a fixture and replace every string value with one containing a `\\` escape. That forces every string into the slow path and shows how much of the measured speedup was coming from the escape-free-scan-plus-memcpy path. If the numbers barely move, memchr was pulling less weight than the analysis suggests; if they collapse, it was pulling more.

**Small-int cache contribution** *(§3)*. Run a fixture of integer IDs all above 256 (e.g. `{"id": 10000 + i}` instead of `{"id": i}`). The cached-singleton path disappears and every `PyInt` becomes a fresh allocation. The delta is the cache's contribution.

**Int singleton sanity check** *(§3)*. `id(42) == id(42)` returns `True`; `id(1000) == id(1000)` returns `False`. Confirms the `[−5, 256]` pool is what the analysis claims.

The point of each of these is to turn a qualitative claim ("this helps because X") into a number you can point to. If any of them don't behave as the analysis predicts, the analysis is wrong somewhere.