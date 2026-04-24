## `memchr2` for string scanning
 📁 `src/stream.rs` and `src/python_bindings.rs` (both call `memchr2` on string bodies); `src/tokenizer.rs` (the earlier escape-free fast-path scaffold).

Because strings dominate JSON payloads by byte count, the inner loop that drives any JSON parser is "find the end of this
string." Given:

```
"hello world","name":...
 ^^^^^^^^^^^^
 we want to know where the closing quote is
```
A naive loop checks each byte: `is this "? is this \? if neither, advance`. That's one branch per byte.

Escape-free strings in particular are a long run of uninteresting bytes the parser just needs
to pass through. A scalar loop checks each byte with a compare-and-branch, which modern CPUs pipeline well but still execute
one byte per cycle at best.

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

Also, SIMD dispatch in `memchr` is *runtime*, so the crate works on
any x86-64 binary without the caller thinking about `target-cpu` flags.

## Why the earlier escape-free fast path matters here

`memchr2` is the headline, but it only works because earlier
allocation-hygiene work in the tokenizer had already established "scan
the string body as a contiguous byte region looking for `"` or `\`"
as the fast-path shape:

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

Without a contiguous span structured that way, there's no single slice
to feed to `memchr2`. The combined effect across the two commits is
larger than either in isolation: one commit establishes the shape of
the fast path, the next turns the scan inside that shape from scalar
to SIMD. Two details in that earlier fast path matter beyond the
obvious "exit on `"`": the `from_utf8_unchecked` has a load-bearing
safety argument (the input came in as `&str`, `"` is ASCII, ASCII
bytes never land inside multi-byte UTF-8 sequences, so the slice
boundary is a valid char boundary), and the slow path pre-extends its
buffer with the clean prefix already scanned before processing escapes:
so even an escape-containing string doesn't re-scan the bytes it
already walked past.

This is the single highest-leverage line-level change in the range:
one function call, order-of-magnitude effect on the hottest loop —
combined with the architectural decision that set it up.

---

« [[← 4. FxHashMap|FxHashMap-Hash-Selection]] · [[Home]] · Next: [[6. mem::replace →|mem-replace-in-advance]]
