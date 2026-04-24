## Why was the original slow? (3 min)

My week-5 parser had two stages, each walking the whole input:

```rust
// pass 1: tokenize                     pass 2: parse
   ───────────────                      ─────────────
"{\"n\":1}"  ─►  [LBrace,                ─►  JsonValue::Object({
                  String("n"),                    "n" => Number(1.0)
                  Colon,                      })
                  Number(1.0),
                  RBrace]
```

In this model, every `Token::String("n")` is a heap allocation. For a 65 KB document with 2000 inner objects, that's thousands of `String`s built before the parser has looked at a single `{` or `}`. The tokens live in a `Vec<Token>` which the parser then walks from front to back[^walk]. That vector is ~40+ bytes per entry on top of the string allocations.


CPython's `json.loads` is a single-pass C parser: one walk over the input, directly into the output dict/list tree; that's the model we
need to match.


### 3a. Eliminating `Vec<Token>` — the dispatcher change (6 min)

**Old dispatcher.** Pulled tokens off a pre-built vec:

```rust
// old parser.rs (simplified)
fn parse_value(&mut self) -> Result<JsonValue, JsonError> {
    let token = self.advance().ok_or(...)?;  // pops from Vec<Token>
    match token {
        Token::Null        => Ok(JsonValue::Null),
        Token::Boolean(b)  => Ok(JsonValue::Boolean(b)),
        Token::Number(n)   => Ok(JsonValue::Number(n)),
        Token::String(s)   => Ok(JsonValue::Text(s)),
        Token::LeftBracket => self.parse_array(),   // recurse
        Token::LeftBrace   => self.parse_object(),  // recurse
    }
}
```

**New dispatcher.** Matches on the next raw byte; no `Token` is ever
constructed:

```rust
// new src/stream.rs
fn parse_value(&mut self) -> Result<JsonValue, JsonError> {
    match self.peek() {
        Some(b'{') => { self.position += 1; self.parse_object() }
        Some(b'[') => { self.position += 1; self.parse_array()  }
        Some(b'"') => { self.position += 1;
                        let s = self.parse_string_body()?;
                        Ok(JsonValue::Text(s)) }
        Some(b't') => { self.expect_keyword(b"true")?;
                        Ok(JsonValue::Boolean(true)) }
        Some(b'f') => { self.expect_keyword(b"false")?;
                        Ok(JsonValue::Boolean(false)) }
        Some(b'n') => { self.expect_keyword(b"null")?;
                        Ok(JsonValue::Null) }
        Some(b'-') | Some(b'0'..=b'9') => {
            let n = self.parse_number()?;
            Ok(JsonValue::Number(n))
        }
        // ... error cases elided
    }
}
```

Same recursive-descent shape. Same functions calling each other. The
difference: we dispatch on raw `u8` bytes (`b'{'` is the byte `0x7B`)
instead of on `Token` enum variants someone else built.

> **Beginner aside — `b'{'`:** the `b` prefix means "byte literal." It's
> a `u8`, not a `char`. JSON's structural characters are all ASCII, so
> comparing bytes is both safe and faster than comparing chars.

**What disappears:**
- The whole tokenize phase.
- The `Vec<Token>`.
- Every `Token::String(...)` allocation — thousands on a large document.

**Teaching moment — recursive descent.** Each grammar rule gets one
function:
- `parse_value` → dispatches by looking at the next char
- `parse_array` → consumes `[`, loops calling `parse_value`, expects
  `]`
- `parse_object` → consumes `{`, loops calling
  `parse_string_body` + `parse_value`, expects `}`

The recursion matches the nesting one-to-one. `[1, [2, [3]]]` just
means `parse_array` calls `parse_value` which calls `parse_array`
again.

> **Teacher-depth note:** this is also why JSON has no grammar
> ambiguity and doesn't need a parser generator — LL(1) with a
> one-token lookahead.

**`Vec<char>` → `&[u8]` in the tokenizer** *(memory · `src/tokenizer.rs`)*
The old tokenizer eagerly UTF-8-decoded the entire input into a `Vec<char>` (4 bytes per ASCII byte) before doing anything. Switching to `&[u8]` is O(1) — `input.as_bytes()` on a `&str` is the same memory reinterpreted — and the tokenizer now borrows from the caller's buffer (the `'a` lifetime is what lets it compile without copying). This is the architectural prerequisite for every byte-level optimisation that follows: `memchr2` (#5), the `mem::replace` trick over `Token::String` (#6), and the direct Rust→Python byte copy (#1 and #2) all assume the parser is walking a byte slice.

[^walk]: this is the same perf shape you see in programming language implementations — eager AST construction vs. lazy / inline interpretation. Lua, for instance, famously skips the full AST phase.