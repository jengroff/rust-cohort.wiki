# Supporting changes that didn't make the interesting list

« [[← 8. Benchmark fixes|Benchmark-Methodology]] · [[Home]] · Next: [[Residual concerns →|Residual-Concerns]]

These are the work-horse items in the commit range. Each matters; none
of them is the thing a reader should remember.

## `Vec<char>` → `&[u8]` in the tokenizer

*memory · `src/tokenizer.rs`*

The old tokenizer eagerly UTF-8-decoded the entire input into a
`Vec<char>` (4 bytes per ASCII byte) before doing anything. Switching
to `&[u8]` is O(1): `input.as_bytes()` on a `&str` is the same memory
reinterpreted — and the tokenizer now borrows from the caller's
buffer (the `'a` lifetime is what lets it compile without copying).

This is the architectural prerequisite for every byte-level
optimisation that follows: [[memchr2|memchr2-Force-Multiplier]],
the [[mem::replace trick over Token::String|mem-replace-in-advance]],
and the direct Rust→Python byte copy
([[allocator seam|Rust-Python-Allocator-Seam]] and
[[Cow fast path|Cow-Str-Fast-Path]]) all assume the parser is walking
a byte slice.

## Release profile tuning

*speed · `Cargo.toml`*

`lto = "fat"` and `codegen-units = 1` in `Cargo.toml`. LTO lets the
optimiser see across crate boundaries at link time, which matters
because `memchr2` and `FxHashMap` live in other crates and their hot
functions want to inline into the parser's hot loop. `codegen-units
= 1` removes the intra-crate boundary too. Combined effect: 5–15% on
hot code, no source changes required.

## Baseline instrumentation

*`src/python_bindings.rs` + `python/rust_json_parser/__main__.py`*

Exposed `benchmark_performance` through PyO3 and wired up
`simplejson` as a reference. No optimisation in this commit; its role
is measurement. None of the later wins could have been quantified
without it.

---

« [[← 8. Benchmark fixes|Benchmark-Methodology]] · [[Home]] · Next: [[Residual concerns →|Residual-Concerns]]
