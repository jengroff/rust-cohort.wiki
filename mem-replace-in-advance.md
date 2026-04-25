# `std::mem::replace` in `advance()`

> 📁 [`src/parser.rs`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/src/parser.rs): the two-pass `advance()`.

**A note on relevance.** This change predates the streaming parser and lives on the preserved-for-pedagogy two-pass path. The perf impact is historical — `parse_json` no longer routes through `Vec<Token>` at all — but the Rust idiom it showcases is timeless, and it shows up all over the standard library (`Option::take`, `mem::swap`, `Vec::swap_remove`). Worth a page on its own for the idiom alone.

---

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

`std::mem::replace(&mut self.tokens[i], Token::Null)` sidesteps the clone by swapping the real token *out* of the vec and putting a sentinel in its place. The vec still owns valid `Token`s — they're just `Null`s now — and the real token's heap data gets handed to the parser with no copy.

This is exactly the mechanism behind `Option::take` in the standard library (`Option::take` is literally `mem::replace(self, None)`). Recognising the pattern is what matters.

> **_Side note — three-way compare:_** it's the kind of ownership-aware trick that a **C programmer can't do** (no moves), a **Python programmer doesn't need** (reference semantics), and a **Rust programmer has to explicitly reach for** because `.clone()` is the path of least resistance.

Small change, disproportionate effect on any document with many string tokens — and a nice showcase of a Rust ownership idiom that doesn't have direct analogues in C or Python.

---

[[← Benchmark methodology|Benchmark-Methodology]] · [[Home]]
