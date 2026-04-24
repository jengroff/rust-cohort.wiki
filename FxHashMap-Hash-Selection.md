# 4. Threat-model-aware hash selection (FxHashMap)

*speed*

« [[← 3. int/float split|Integer-Float-Small-Int-Cache]] · [[Home]] · Next: [[5. memchr2 →|memchr2-Force-Multiplier]]

> 📁 `src/value.rs`: the `JsonObject` type alias; used throughout
> `src/parser.rs` and `src/stream.rs`.

**SipHash** is a cryptographic-grade PRF designed to defend against
hash-flooding attacks. For a JSON parser called from trusted
application code, that threat model doesn't apply. The keys are
whatever the application already decided to parse; there's no
adversary inserting deliberate collisions because the application
controls what gets passed to the parser. Paying for cryptographic hash
strength on every `insert` buys nothing in this setting.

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

« [[← 3. int/float split|Integer-Float-Small-Int-Cache]] · [[Home]] · Next: [[5. memchr2 →|memchr2-Force-Multiplier]]
