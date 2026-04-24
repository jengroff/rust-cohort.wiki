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

In this model, every `Token::String("n")` is a heap allocation. For a 65 KB document with 2000 inner objects, that's thousands of `String`s built before the parser has looked at a single `{` or `}`. The tokens live in a `Vec<Token>` which the parser then walks from front to back. 

That vector is ~40+ bytes per entry on top of the string allocations. CPython's `json.loads` is a single-pass C parser: one walk over the input, directly into the output dict/list tree, and so that's the model we need to match.

### Eliminating `Vec<Token>`

_before_: dispatcher pulled tokens off a pre-built `Vec`:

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

_after_: dispatcher matches on the next raw byte:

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
The new dispatcher has the same recursive-descent shape, and the same functions calling each other, 
but it dispatches on raw `u8` bytes (`b'{'` is the byte `0x78`) instead of on `Token` enum variants.

As a result, the whole tokenize phase disappears and `Vec<Token>` and every `Token::String(...)` allocation.

**What disappears:**
- The whole tokenize phase.
- The `Vec<Token>`.
- Every `Token::String(...)` allocation — thousands on a large document.

> **_Rust syntax aside_ — `b'{'`:** the `b` prefix means "byte literal." It's
> a `u8`, not a `char`. JSON's structural characters are all ASCII, so
> comparing bytes is both safe and faster than comparing chars.
