# How to verify the claims empirically

« [[← Residual concerns|Residual-Concerns]] · [[Home]]

The analysis in this wiki is causal: "X helps because of Y." Useful
checks to confirm the causal chain on your own hardware:

## Noise floor

Run `benchmark_performance` three times on the same machine. The
run-to-run variance sets a lower bound on the size of a speedup claim
that's meaningful.

## FxHashMap contribution

*([[§4|FxHashMap-Hash-Selection]])*

Swap `pub type JsonObject = FxHashMap<...>` back to
`pub type JsonObject = std::collections::HashMap<...>` and re-benchmark.
The gap you measure is the SipHash vs. FxHash cost at current object
sizes — worth knowing when deciding whether a future change to the
threat model would be expensive to revert.

## `memchr2` fast-path contribution

*([[§5|memchr2-Force-Multiplier]])*

Take a fixture and replace every string value with one containing a
`\\` escape. That forces every string into the slow path and shows
how much of the measured speedup was coming from the
escape-free-scan-plus-memcpy path. If the numbers barely move,
`memchr` was pulling less weight than the analysis suggests; if they
collapse, it was pulling more.

## Small-int cache contribution

*([[§3|Integer-Float-Small-Int-Cache]])*

Run a fixture of integer IDs all above 256 (e.g. `{"id": 10000 + i}`
instead of `{"id": i}`). The cached-singleton path disappears and
every `PyInt` becomes a fresh allocation. The delta is the cache's
contribution.

## Int singleton sanity check

*([[§3|Integer-Float-Small-Int-Cache]])*

```python
>>> id(42) == id(42)
True
>>> id(1000) == id(1000)
False
```

Confirms the `[−5, 256]` pool is what the analysis claims.

---

The point of each of these is to turn a qualitative claim ("this
helps because X") into a number you can point to. If any of them
don't behave as the analysis predicts, the analysis is wrong somewhere.

« [[← Residual concerns|Residual-Concerns]] · [[Home]]
