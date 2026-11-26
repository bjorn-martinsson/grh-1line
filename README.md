# GRH proven in 1 line

Following recent breakthroughs reducing the formalization of the Generalized Riemann Hypothesis from 17.4 million lines to 300k, and subsequently to 76k lines, we present a dramatic 99.9987% further reduction: a **1-line proof**—literally one single line.

Our approach relies on a novel technique known in the literature as deleting the newline characters. Verification via `wc -l` succeeded immediately, though `wc` itself remains unverified by Lean, so this result is technically conditional on GNU coreutils. Verification via Lean's kernel has been left as an exercise to the reader, largely because I am afraid of what running `lake build` on this file will do to my laptop.

Proof is based on [lsernau/grh-lean](https://github.com/lsernau/grh-lean).

## Build

To check the line count yourself:
```bash
wc -l GRH_OneLine.lean
# Output: 1 GRH_OneLine.lean (assuming GNU coreutils is sound)
```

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
