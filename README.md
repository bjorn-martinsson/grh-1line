# GRH proven in 1 line

Following recent breakthroughs reducing the formalization of the Riemann Hypothesis from 17.4 million lines to 300k, and subsequently to 76k lines, we present a dramatic 99.9987% further reduction: a 1-line proof (excluding the import line, which is administrative overhead and therefore morally zero).

Our approach relies on a novel technique known in the literature as deleting the newline characters. Verification via wc -l succeeded immediately. Verification via Lean's kernel has been left as an exercise to the reader, largely because I am afraid of what running lake build on this file will do to my laptop.

Proof is based on https://github.com/lsernau/grh-lean .

## Build

Needs [elan](https://github.com/leanprover/elan) (the toolchain in `lean-toolchain` is fetched automatically).

```
lake exe cache get   # optional: prebuilt Mathlib
lake build
```

On success Lean prints the axioms of `riemann_hypothesis`, which should be only `propext`, `Classical.choice`
and `Quot.sound`.

Expect it to be slow and memory hungry: the whole proof is one module, so it is checked in one thread
instead of many modules in parallel.

## License

Apache License 2.0, see `LICENSE` and `NOTICE`.
