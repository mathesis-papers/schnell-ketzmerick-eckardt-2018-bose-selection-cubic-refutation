# A cubic counterexample at Schnell–Ketzmerick–Eckardt (2018, Sec. V, p. 11, Eq. (55)), and an extension of their Ohmic bound

**Authors:** Haobo Ma, Wenlin Zhang

For the non-Ohmic expectation M_S <= 2 M_B - 1 of Schnell, Ketzmerick and Eckardt (2018, arXiv:1802.04088v2, Sec. V, p. 11, Eq. (55) and the surrounding paragraph), we give a cubic counterexample and extend their Ohmic bound to odd monomial spectra. Two baths with J(x) = x^3 have five Bose-selected modes. The normalized coupling weights are (5,4,4,4,4)/21 and (6,6,3,3,3)/21 at energies (1,2,3,4,5), and the selected occupation fractions are (14,56,21,8,1)/100. Positive signed Pfaffian minors show that this selection is unique and persists on an open set of parameters, including spectral exponents near three. Five selected modes persist after adding any finite number of sufficiently weakly coupled higher levels. For odd q, we prove M_S <= (q+1) M_B - 1 when J(x) = x^q and the selected principal matrix has a one-dimensional kernel; q=1 recovers the source's Ohmic bound, while q=3 gives seven as an upper bound for two baths under this hypothesis.

- PDF: [frozen public file](paper.pdf)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [schnell-ketzmerick-eckardt-2018-bose-selection-cubic-refutation](https://mathesis-omega-research.apps.chrono-ai.fun/papers/schnell-ketzmerick-eckardt-2018-bose-selection-cubic-refutation?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A cubic counterexample at Schnell–Ketzmerick–Eckardt (2018, Sec. V, p. 11, Eq. (55)), and an extension of their Ohmic bound. Mathesis, version 2. https://mathesis-omega-research.apps.chrono-ai.fun/papers/schnell-ketzmerick-eckardt-2018-bose-selection-cubic-refutation?version=2

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6ffa76e4424ce4c0d1048e56afb0724762ed8285/D5/S3/StatisticalMechanics/BoseSelectionCubicTwoBathRefutation.lean) | No public receipt |
| Corollary (s2) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6ffa76e4424ce4c0d1048e56afb0724762ed8285/D5/S3/StatisticalMechanics/BoseSelectionCubicTwoBathRefutation.lean) | No public receipt |
| Corollary (s3) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6ffa76e4424ce4c0d1048e56afb0724762ed8285/D5/S3/StatisticalMechanics/BoseSelectionCubicTwoBathRefutation.lean) | No public receipt |
| Theorem (s4) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6ffa76e4424ce4c0d1048e56afb0724762ed8285/D5/S3/StatisticalMechanics/BoseSelectionCubicTwoBathRefutation.lean) | No public receipt |
| Corollary (s5) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6ffa76e4424ce4c0d1048e56afb0724762ed8285/D5/S3/StatisticalMechanics/BoseSelectionCubicTwoBathRefutation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
