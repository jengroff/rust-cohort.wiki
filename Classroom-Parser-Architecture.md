# 7. Keeping the classroom parser alive next to the streaming one

*architecture*

« [[← 6. mem::replace|mem-replace-in-advance]] · [[Home]] · Next: [[8. Benchmark fixes →|Benchmark-Methodology]]

> 📁 `src/parser.rs` + `src/tokenizer.rs` (preserved two-pass
> pedagogical path), `src/stream.rs` (streaming rewrite),
> `src/lib.rs` (top-level entrypoint that delegates).

The streaming rewrite replaced a textbook lexer/parser split (a
`Tokenizer` producing a `Vec<Token>`, then a `JsonParser` consuming
it) with a single recursive-descent pass that dispatches directly on
the next byte: no `Token` is ever constructed. The old design is
*pedagogically* clean (it's how compilers courses teach lexing and
parsing) but a bad fit for JSON specifically, because on a 65 KB
document the tokenizer produces thousands of `Token::String(String)`
allocations before the parser has glanced at a single byte of
structure, most of which are immediately consumed and dropped, plus
an enum-discriminant-plus-payload overhead per token, plus no cache
locality.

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

The new one in `src/stream.rs` dispatches on the raw next byte, same
recursive-descent shape, completely different allocation profile:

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

What makes the commit *tasteful* rather than just effective — and
what puts it on this list — is that the old two-pass implementation
**isn't deleted**. It's preserved as `crate::parser`, the top-level
`parse_json` delegates to `stream::parse`, and the classroom
exposition stays intact. The decision to keep the pedagogical path
alive next to the fast path is explicit: the lexer/parser split is
still the right way to *teach* parsing, it's just not the right way
to *ship* a JSON parser.

Most rewrites face a binary choice between "delete the old thing" and
"fork the codebase"; this one found a third option that let both
serve their respective audiences inside a single crate with a single
entrypoint. That's a distinction most optimisation rewrites don't
bother making.

---

« [[← 6. mem::replace|mem-replace-in-advance]] · [[Home]] · Next: [[8. Benchmark fixes →|Benchmark-Methodology]]
