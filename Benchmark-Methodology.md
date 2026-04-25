# Benchmark methodology

> 📁 [`python/rust_json_parser/__main__.py`](https://github.com/jengroff/rust-cohort/blob/main/rust-json-parser/python/rust_json_parser/__main__.py): the simplejson pure-Python patch and the diversified fixtures.

The performance-relevant content in this commit is what it *fixes* about the measurement setup, not new code on the hot path.

## Forcing simplejson into pure-Python mode

The `simplejson` package on PyPI ships a C accelerator called `_speedups`: a native extension module that `simplejson.loads` automatically detects and uses when available. Out-of-the-box, `simplejson.loads` is, effectively, a second C parser. Benchmarking "our Rust parser vs. Python's `json` vs. `simplejson`" as a three-column comparison without disabling `_speedups` is actually "Rust vs. C (stdlib) vs. C (third-party)": which is not what the week-6 exercise is about.

The fix monkey-patches `py_make_scanner` and `py_scanstring` onto a fresh `JSONDecoder` instance before running the benchmark:

```python
def _force_pure_python_simplejson() -> bool:
    """Disable simplejson's C accelerators for the rest of the process.

    simplejson ships a `_speedups` C extension; when it's installed (which
    is the default for binary wheels), `simplejson.loads` is almost as fast
    as CPython's `json.loads`. That makes the simplejson column in our
    benchmark measure Rust-vs-C, not Rust-vs-pure-Python.

    We build a `JSONDecoder` and swap out its scanner/scanstring for the
    pure-Python implementations, then replace `simplejson.loads` at the
    module level. PyO3's `py.import("simplejson")` returns the same module
    object, so the Rust-side benchmark picks up the patched `loads`.
    """
    import simplejson
    try:
        from simplejson.decoder import JSONDecoder, py_scanstring
        from simplejson.scanner import py_make_scanner
    except ImportError:
        return False
    try:
        dec = JSONDecoder()
        dec.parse_string = py_scanstring
        dec.scan_once = py_make_scanner(dec)
        simplejson.loads = dec.decode
    except Exception:
        return False
    return True
```

Those are the two functions `_speedups` overrides; overriding them back to their pure-Python implementations forces `simplejson.loads` to execute its Python code path. The simplejson column now measures what it claims to: a pure-Python JSON parser, as a reference for how a competent implementation *in Python* performs.

## Fixture diversification

The original fixtures were very kind to this parser. Records were mostly small integer IDs and short strings: the exact shapes that the direct-builder optimisations were tuned for (small-int cache, `memchr2` on escape-free strings, the **`Cow<'a, str>`** fast path on clean keys). A benchmark composed entirely of those paths is going to report numbers well above what any realistic workload will actually see, because real JSON contains floats, booleans, nested objects, and occasional longer/escaped strings that route to the slower paths.

I added per-record floats, booleans, and a nested **`address`** sub-object across all size tiers, plus an XLarge (~500 KB) case and a 228-deep nesting case. The diversification exercises the slow-path float parse, the **`PyBool`/`PyNone`** branches in `parse_value`, and the nested `parse_object` recursion. The result is a smaller headline multiplier: Medium drops from an earlier claim of ~1.65× to ~1.40×, though part of that is the Medium fixture growing from ~3 KB to ~11 KB rather than a pure methodological correction: but the smaller number is the *honest* number.

---

[[← Cow fast path|Cow-Str-Fast-Path]] · [[Home]] · [[mem::replace idiom →|mem-replace-in-advance]]
