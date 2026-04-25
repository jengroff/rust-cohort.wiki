# `memchr2` as a force multiplier for a prior design choice

> 📁 [`src/stream.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/stream.rs) and [`src/python_bindings.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/python_bindings.rs) (both call `memchr2` on string bodies); [`src/tokenizer.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/tokenizer.rs) (the earlier escape-free fast-path scaffold).

The inner loop over a string body — scan until `"` or `\` — is the hottest (lol) piece of code in any JSON parser, because strings dominate JSON payloads by byte count. Escape-free strings in particular are a long run of uninteresting bytes the parser just needs to pass through. A scalar loop checks each byte with a compare-and-branch, which modern CPUs pipeline well but still execute one byte per cycle at best.

> **_Concept refresher — SIMD:_** one CPU instruction on 16+ bytes at a time. Intel has had them since SSE2 in ~2001. For byte-scanning workloads they're 5–10× faster than a per-byte loop. The Rust program doesn't need to write any assembly — it just calls `memchr2` and the crate picks the best SIMD it can find at runtime.

`memchr::memchr2` uses SIMD to compare 16 or 32 bytes at a time
against a pair of target bytes:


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

**The fast path matters a lot.** Most JSON string values don't
contain `\`. When we find the closing `"` first, the string decodes
in one `memcpy` (copy the scanned bytes straight into a `String`)
instead of a per-byte escape loop.


> **_Concept refresher — `unsafe`:_** A block marked `unsafe { ... }` lets you do things the compiler can't verify — most commonly, cast raw bytes to a string without re-checking UTF-8 validity. You owe the reader a comment explaining *why it's safe anyway*. We use `unsafe` in exactly two places in this parser and both times it's because the input came in as a `&str`, which Rust already guarantees is valid UTF-8.

So, is `unsafe` ok here? -->

```rust
let s = unsafe {
    std::str::from_utf8_unchecked(&bytes[start..end])
    }.to_owned();
```

Yes, because the input came in as `&str`, so Rust has already checked that it's valid UTF-8. Also, the character `"` is ASCII (one byte, 0x22), and ASCII bytes never appear inside multi-byte UTF-8 sequences. Therefore, slicing on a `"` position is always on a character boundary.

Said in a fancy, non-technical way: the `unsafe` is justified by invariants established outside the function.

## Why this only works because of earlier work

`memchr2` is the headline, but it only fires because the tokenizer had already been rewritten to scan string bodies as a contiguous byte region looking for `"` or `\`. That came from an earlier allocation-hygiene pass:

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

Without a contiguous span structured that way, there's no single slice to feed to `memchr2`. The combined effect of the two commits is larger than either in isolation: one establishes the shape of the fast path, the other turns the scan inside that shape from scalar to SIMD.

> **_Side note:_** the slow path also pre-extends its buffer with the clean prefix it already scanned before processing escapes — so even an escape-containing string doesn't re-walk the bytes it already passed through. Small detail, real effect on strings with escapes near the end.

---

[[← Streaming parser|Streaming-Parser]] · [[Home]] · [[Threat-model-aware hashing →|FxHashMap-Hash-Selection]]
