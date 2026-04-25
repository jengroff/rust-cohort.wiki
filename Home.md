# Performance-impacting changes in Rust JSON parser

> Five themes account for essentially all of the delta: baseline
> instrumentation, allocation hygiene, single-pass streaming, a direct
> Rust→Python builder, and benchmark methodology.

> **_New to Rust, coming from Python?_** Start with the [[Concept primer for Python developers|Concept-Primer-for-Python-Devs]]: five sections covering strings/bytes, ownership, lifetimes, PyO3, and CPU-level performance. The rest of the wiki assumes those.

## What changed, in numbers

**Before** — week-5 PyO3 extension, original benchmark with
C-accelerated `simplejson` and int-only fixtures:

| Input         | Rust vs `json` (C) |
| :------------ | :----------------- |
| Small · 25 B  | 1.49× faster       |
| Medium · 3 KB | **3.5× slower**    |
| Large · 66 KB | **2.2× slower**    |

**After** — diversified fixtures (floats/bools/nested address),
`simplejson` monkey-patched to pure-Python:

| Input          | Size     | Rust vs `json` (C) | Rust vs `simplejson` (pure-Python) |
| :------------- | :------- | :----------------- | :--------------------------------- |
| Small          | 109 B    | 3.36× faster       | 13.99× faster                      |
| Medium         | 11 KB    | 1.40× faster       | 13.27× faster                      |
| Large          | 118 KB   | 1.48× faster       | 15.71× faster                      |
| XLarge         | 548 KB   | 1.15× faster       | 9.13× faster                       |
| Deeply nested  | 228 deep | 1.19× faster       | 21.78× faster                      |

## How the work breaks down

Each page below covers one decision in the work.

1. [[Streaming parser|Streaming-Parser]]
2. [[memchr2 fast path & force multiplier|memchr2-Fast-Path]]
3. [[Threat-model-aware hash selection|FxHashMap-Hash-Selection]]
4. [[The Rust↔Python allocator seam|Rust-Python-Allocator-Seam]]
5. [[Integer/float split and the small-int cache|Integer-Float-Split]]
6. [[Cow<'a, str> on the string fast path|Cow-Str-Fast-Path]]
7. [[Benchmark methodology|Benchmark-Methodology]]
8. [[std::mem::replace in advance(), a Rust-idiom showcase|mem-replace-in-advance]]

## Architectural threads

These ideas recur across the pages above and aren't really one-page topics. The [[concept primer|Concept-Primer-for-Python-Devs]] introduces them; the list below is an index of where each one shows up most heavily.

- **Strings, bytes, UTF-8**: [[Streaming parser|Streaming-Parser]], [[memchr2 fast path|memchr2-Fast-Path]], [[Cow fast path|Cow-Str-Fast-Path]], [[Allocator seam|Rust-Python-Allocator-Seam]]
- **Allocation as a visible cost**: every page, but especially [[mem::replace idiom|mem-replace-in-advance]] and [[Allocator seam|Rust-Python-Allocator-Seam]]
- **Rust↔Python FFI boundary**: [[Allocator seam|Rust-Python-Allocator-Seam]], [[int/float split|Integer-Float-Split]], [[Cow fast path|Cow-Str-Fast-Path]]
- **CPU-level performance (SIMD, cache, branches)**: [[memchr2 fast path|memchr2-Fast-Path]], with build-time inlining notes in [[Benchmark methodology|Benchmark-Methodology]]
- **Trusted-input threat model**: [[FxHashMap|FxHashMap-Hash-Selection]], [[int/float split|Integer-Float-Split]] (overflow accepted as bounded loss)

## Acknowledgments

I built this parser during the 6-week Rust-for-Python-developers course taught by [Jim Hodapp](https://refactorcoach.com/coaching/) and [Bob Belderbos](https://belderbos.dev/coaching/rust/). The performance work documented above came after the main coursework wrapped, but it stands directly on the Rust foundation they laid: ownership, borrowing, lifetimes, idiomatic recursive descent, the discipline of letting the compiler check the things humans get wrong. Any speed in the explanations here is theirs; any remaining naïveté is mine.