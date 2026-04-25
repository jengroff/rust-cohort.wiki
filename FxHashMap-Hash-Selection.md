# Threat-model-aware hash selection


> 📁 [`src/value.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/value.rs): the `JsonObject` type alias; used throughout
> [`src/parser.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/parser.rs) and [`src/stream.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/stream.rs).

Rust's standard library `HashMap` uses **SipHash** as its hasher.
SipHash is a cryptographic-grade PRF designed to defend against hash-flooding attacks
where an attacker crafts keys that all hash to the same bucket, turning your O(1) map into O(n).

For a JSON parser called from trusted application code, that threat model doesn't apply. The keys are whatever the application already decided to parse; there's no adversary inserting deliberate collisions because the application controls what gets passed to the parser. Paying for cryptographic hash strength on every `insert` buys nothing in this setting.

> **TL;DR** -> We don't need that protection. Our keys come from JSON we've already
> chosen to parse.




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


**FxHash** is a simple Wang-style multiplicative hash. For the short
keys typical of JSON objects (5–20 characters) the speedup on hash
computation alone is significant.

---

Some **hash function** _pointers_ (see what I did there?) ->
- **A hash function** takes a key (the string `"name"`) and returns a
  number (like `0x9a3b2f01`). That number picks which bucket to use.
  Faster hash → faster inserts and lookups.
- **FxHash is a Wang-style multiplicative hash** —> a handful of
  instructions. SipHash is a full cryptographic round function.
  For short keys the gap is ~3–5×.
- **We used a type alias, not a bare switch.** `pub type JsonObject
  = FxHashMap<...>` means if we later want to switch to `IndexMap`
  (preserves insertion order) or `BTreeMap` (ordered), we change one
  line in `value.rs`.

> **_Side note:_** **`rustc-hash`** is the same hash **`rustc`** itself uses internally. It's inappropriate for user-facing network input but ideal for trusted local data — which is exactly our situation.

---

[[← memchr2 fast path|memchr2-Fast-Path]] · [[Home]] · [[Rust↔Python allocator seam →|Rust-Python-Allocator-Seam]]
