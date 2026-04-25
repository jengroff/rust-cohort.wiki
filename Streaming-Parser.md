# Streaming parser

> 📁 [`src/parser.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/parser.rs) + [`src/tokenizer.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/tokenizer.rs) (preserved two-pass pedagogical path), [`src/stream.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/stream.rs) (streaming rewrite), [`src/lib.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/lib.rs) (top-level entrypoint that delegates).

## Replacing lexer/parser with a streaming parser

My week-5 parser had two stages, each scanning the whole input:

```rust
// pass 1: tokenize                     pass 2: parse
   ───────────────                      ─────────────
"{\"n\":1}"  ─►  [LBrace,                ─►  JsonValue::Object({
                  String("n"),                    "n" => Number(1.0)
                  Colon,                      })
                  Number(1.0),
                  RBrace]
```

In this model, every `Token::String("n")` is a heap allocation. For a 65 KB document with 2000 inner objects, that's thousands of `String`s built before the parser has looked at a single `{` or `}`. The tokens live in a `Vec<Token>` which the parser then consumes from front to back.  

### Dispatching on the raw next byte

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
On a 65 KB document, the old tokenizer produced thousands of `Token::String(String)` allocations before the parser has glanced at a single byte of structure, most of which are immediately consumed and dropped, plus an enum-discriminant-plus-payload overhead per token, plus no cache locality.

The new one in `src/stream.rs` dispatches on the raw next byte: same recursive-descent shape, completely different allocation profile:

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
Same recursive-descent shape. Same functions calling each other. The
difference: we dispatch on raw `u8` bytes (`b'{'` is the byte `0x7B`)
instead of on `Token` enum variants. 

> **_Concept refresher — `b'{'`:_** the `b` prefix means "byte literal." It's a `u8`, not a `char`. JSON's structural characters are all ASCII, so comparing bytes is both safe and faster than comparing chars.

The old two-pass implementation **isn't deleted**. It's preserved as `crate::parser`, the top-level `parse_json` delegates to `stream::parse`, and the classroom exposition stays intact. I explicitly wanted to keep the pedagogical path alive next to the fast path; the lexer/parser split is still the right way to teach parsing, it's just not as fast as the streaming version :-). 




---

[[Home]] · [[memchr2 fast path →|memchr2-Fast-Path]]
