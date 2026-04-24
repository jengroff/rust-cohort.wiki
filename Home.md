# Performance-impacting changes in Rust JSON parser

> Five themes account for essentially all of the delta: baseline
> instrumentation, allocation hygiene, single-pass streaming, a direct
> Rust→Python builder, and benchmark methodology.

This wiki unpacks the performance work that turned a week-5 PyO3 extension
losing 3.5× on medium-sized JSON into a parser that beats CPython's C
`json` module across every size we test. Each page digs into one decision:
what it did, why it helped, and where the code lives.

---
**Contents**
1. [[Streaming parser|Streaming-Parser]]
2. [[memchr2 fast path|memchr2-Fast-Path]]
3. [[FxHashMap|FxHashMap-Hash-Selection]]
4. [[[The Rust↔Python allocator seam]|Rust-Python-Allocator-Seam]]
5. [[int/float split|Integer/Float-Split]]
6. [[Cow fast path|Cow-Str-Fast-Path]]
7. [[Benchmark fixes|Benchmark-Methodology]]
---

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

---


