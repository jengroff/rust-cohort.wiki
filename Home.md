# Performance-impacting Changes in Rust JSON Parser

> Five themes account for essentially all of the delta: baseline
> instrumentation, allocation hygiene, single-pass streaming, a direct
> Rust→Python builder, and benchmark methodology.

This wiki unpacks the performance work that turned a week-5 PyO3 extension
losing 3.5× on medium-sized JSON into a parser that beats CPython's C
`json` module across every size we test. Each page digs into one decision:
what it did, why it helped, and where the code lives.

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

## The interesting decisions

Ordered by the (subjective) criterion of how interesting they are as
decisions — not by raw speedup. Each links to its own page.

1. [[1. The Rust↔Python allocator seam|Rust-Python-Allocator-Seam]] — *memory (speed flows from it)*
2. [[2. Cow<'a, str> on the string fast path|Cow-Str-Fast-Path]] — *memory*
3. [[3. Integer/float split and the small-int cache|Integer-Float-Small-Int-Cache]] — *memory + speed*
4. [[4. Threat-model-aware hash selection (FxHashMap)|FxHashMap-Hash-Selection]] — *speed*
5. [[5. memchr2 as a force multiplier|memchr2-Force-Multiplier]] — *speed*
6. [[6. std::mem::replace in advance()|mem-replace-in-advance]] — *memory*
7. [[7. Keeping the classroom parser alive next to the streaming one|Classroom-Parser-Architecture]] — *architecture*
8. [[8. Fixing the benchmark to be less flattering|Benchmark-Methodology]] — *methodology*

## Everything else

- [[Supporting changes that didn't make the interesting list|Supporting-Changes]]
- [[Residual concerns|Residual-Concerns]]
- [[How to verify the claims empirically|Verify-Empirically]]
