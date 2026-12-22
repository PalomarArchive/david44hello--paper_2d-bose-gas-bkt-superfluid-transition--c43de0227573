# Superfluid and normal phases of the dilute two-dimensional Bose gas

This repository contains Lean 4 proofs of all theorems of *Berezinskii-Kosterlitz-Thouless Superfluid Transition Proven for Dilute 2D Continuum Bose Gases*. The gas consists of `N` bosons on a square torus of side `L`, in the canonical ensemble, with a repulsive radial interaction of finite range that is nonzero on a set of positive area. Hard disks are allowed.

Four theorems are compared with independent statements. Here `ℓ = log(1/ρ)`, and the density `ρ > 0` is small, depending on the interaction. The bounds hold at each fixed temperature in all samples that are large enough and have a density close enough to `ρ`.

1. **Theorem 1.1** (`Gas.two_phases`). At temperatures `0 < T ≤ ρ/(ℓ log ℓ)` the superfluid fraction is at least `c T/ρ`, and the one-particle density matrix lies between two inverse powers of the distance. At `T ≥ 4πρ/(log ℓ - log log ℓ - C)` the superfluid fraction decays exponentially in `L`, and the density matrix exponentially in the distance.
2. **The endpoints of the two phases** (`Gas.endpoint_bounds`). For small `ρ` they lie in the right order between these two temperatures.
3. **Theorem 2.1** (`Planar.planar_synchronization`). Tests on large discrete tori, when each set `S` of edges is erased with probability at most `p^|S|` with small `p`, and the errors are independent given the erasures, symmetric, with densities on `[-1/2, 1/2]`, and small on the edges that are not erased. The law of each error depends only on its edge and on whether this edge is erased. One test recovers a twist. Without twist, others recover phase differences, up to a factor that may decay like a small power of the distance.
4. **Corollary 10.1** (`Planar.nishimori_line`). Power-law bounds at large `β` and exponential bounds at small `β > 0` for the disorder-averaged planar XY model on the Nishimori line.

The temperatures between the two endpoints are left open, as in the paper. None of these theorems assumes a result from the literature. All proofs use only Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

[Paper](https://doi.org/10.5281/zenodo.25435166) · [Statements](lean/RegistryChallenge.lean) · [Proofs](lean/RegistrySolution.lean) · [Metadata](lean/formalization.yaml) · [How to verify](lean/README.md)

Copyright (C) Dave Goel 2026–now. Licensed under the Apache License 2.0; see [LICENSE](LICENSE).
