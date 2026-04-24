# Performance-impacting changes in Rust JSON parser


> Five themes account for essentially all of the delta: baseline instrumentation, allocation hygiene, single-pass streaming, a direct Rust→Python builder, and benchmark methodology. 

**Contents**

1. [The Rust↔Python allocator seam](#1-the-rustpython-allocator-seam--memory-speed-flows-from-it): *memory (speed flows from it)*
2. [`Cow<'a, str>` on the string fast path](#2-cowa-str-on-the-string-fast-path--memory): *memory*
3. [Integer/float split and the small-int cache](#3-integerfloat-split-and-the-small-int-cache--memory--speed): *memory + speed*
4. [Threat-model-aware hash selection](#4-threat-model-aware-hash-selection-fxhashmap--speed): *speed*
5. [`memchr2` as a force multiplier](#5-memchr2-as-a-force-multiplier-for-a-prior-design-choice--speed): *speed*
6. [`std::mem::replace` in `advance()`](#6-stdmemreplace-in-advance--memory): *memory*



---

## What changed, in numbers

**Before**: week-5 PyO3 extension, original benchmark with C-accelerated simplejson and int-only fixtures:

| Input         | Rust vs `json` (C)  |
| :------------ | :------------------ |
| Small · 25 B  | 1.49× faster        |
| Medium · 3 KB | **3.5× slower**     |
| Large · 66 KB | **2.2× slower**     |

**After**: diversified fixtures with floats/bools/nested address, simplejson monkey-patched to pure-Python:

| Input          | Size      | Rust vs `json` (C) | Rust vs `simplejson` (pure-Python) |
| :------------- | :-------- | :----------------- | :--------------------------------- |
| Small          | 109 B     | 3.36× faster       | 13.99× faster                      |
| Medium         | 11 KB     | 1.40× faster       | 13.27× faster                      |
| Large          | 118 KB    | 1.48× faster       | 15.71× faster                      |
| XLarge         | 548 KB    | 1.15× faster       | 9.13× faster                       |
| Deeply nested  | 228 deep  | 1.19× faster       | 21.78× faster                      |

What follows orders those decisions by the rather subjective criterion of how interesting they are.

