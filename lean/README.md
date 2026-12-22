# Lean 4 formalization of the two-dimensional continuum Bose gas transition

The paper's link is on the [front page of this repository](../README.md).

- **Comparison.** `RegistryChallenge.lean` states the four main theorems with all their definitions, using only Mathlib. Its proofs are left open for the comparison. `RegistrySolution.lean` gives access to the proofs in the library, and `comparator.json` names the theorems.
- **Library.** `BoseGas2D/` proves them. None of these theorems assumes a step of the paper or a result from the literature, and the proofs use only Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

[WHAT_TO_READ.md](WHAT_TO_READ.md) says where the statements and definitions are, how the gas is defined, and where the Lean proof takes another route than the text.

## How to verify

Install [elan](https://github.com/leanprover/elan), which selects the Lean version of `lean-toolchain`. Then run in this folder:

```bash
./scripts/check.sh
```

Expected last line:

```text
PASS Build, source scan and mapped declaration audit.
```

To compare the four theorems with their statements:

```bash
lake comparator --config=comparator.json
```

Copyright (C) Dave Goel 2026–now. Licensed under the Apache License 2.0. See [LICENSE](../LICENSE).
