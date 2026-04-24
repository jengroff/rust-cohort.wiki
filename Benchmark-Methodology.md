# 8. Fixing the benchmark to be less flattering

*methodology*

« [[← 7. Classroom parser|Classroom-Parser-Architecture]] · [[Home]] · Next: [[Supporting changes →|Supporting-Changes]]

> 📁 `python/rust_json_parser/__main__.py`: the `simplejson` pure-Python
> patch and the diversified fixtures.

The performance-relevant content in this commit is what it *fixes*
about the measurement setup, not new code on the hot path.

## Forcing simplejson into pure-Python mode

The `simplejson` package on PyPI ships a C accelerator called
`_speedups`: a native extension module that `simplejson.loads`
automatically detects and uses when available. Out-of-the-box,
`simplejson.loads` is, effectively, a second C parser. Benchmarking
"our Rust parser vs. Python's `json` vs. `simplejson`" as a
three-column comparison without disabling `_speedups` is actually
"Rust vs. C (stdlib) vs. C (third-party)" — which is not what the
week-6 exercise is about.

The fix monkey-patches `py_make_scanner` and `py_scanstring` onto a
fresh `JSONDecoder` instance before running the benchmark:

```python
import simplejson
from simplejson.decoder import JSONDecoder, py_make_scanner
from simplejson.scanner import py_scanstring

def force_pure_python_simplejson():
    decoder = JSONDecoder()
    decoder.parse_string = py_scanstring
    decoder.scan_once = py_make_scanner(decoder)
    return decoder.decode
```

Those are the two functions `_speedups` overrides; overriding them
back to their pure-Python implementations forces `simplejson.loads`
to execute its Python code path. The `simplejson` column now measures
what it claims to: a pure-Python JSON parser, as a reference for how
a competent implementation *in Python* performs.

This kind of fix is dull to write and easy to skip. It's also the
difference between a benchmark that means what it says and a
benchmark that everyone quotes wrong for years.

## Fixture diversification

The original fixtures were very kind to this parser. Records were
mostly small integer IDs and short strings — the exact shapes that
the direct-builder optimisations were tuned for (small-int cache,
`memchr2` on escape-free strings, the `Cow<'a, str>` fast path on
clean keys). A benchmark composed entirely of those paths is going
to report numbers well above what any realistic workload will
actually see, because real JSON contains floats, booleans, nested
objects, and occasional longer/escaped strings that route to the
slower paths.

The commit adds per-record floats, booleans, and a nested `address`
sub-object across all size tiers, plus an XLarge (~500 KB) case and
a 228-deep nesting case. The diversification exercises the slow-path
float parse, the `PyBool`/`PyNone` branches in `parse_value`, and
the nested `parse_object` recursion. The result is a smaller
headline multiplier: Medium drops from an earlier claim of ~1.65× to
~1.40×, though part of that is the Medium fixture growing from ~3 KB
to ~11 KB rather than a pure methodological correction — but the
smaller number is the *honest* number.

Worth naming explicitly: it's conservative in the uncommon direction.
Most benchmark iterations go in the direction of "how can we get a
bigger number" (more iterations, more cache-friendly inputs, tighter
timing loops). Going in the direction of "what inputs make our code
look worst, let's include those" is the opposite reflex and is the
sign of someone actually trying to measure rather than advocate.

---

« [[← 7. Classroom parser|Classroom-Parser-Architecture]] · [[Home]] · Next: [[Supporting changes →|Supporting-Changes]]
