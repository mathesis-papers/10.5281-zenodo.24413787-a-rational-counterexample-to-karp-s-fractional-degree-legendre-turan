# A rational counterexample to Karp's fractional-degree Legendre Turán conjecture

**Authors:** Haobo Ma, Wenlin Zhang

Karp's Conjecture 4 in his 2011 SF21 presentation (physical PDF page 52, repeated on pages 53–54, https://math.nist.gov/~DLozier/SF21/SF21slides/Karp.pdf) fails at mu=3/2, delta=63/64, y=4095/4096: exact rational series bounds give a Legendre Turánian at most -97/5000, with all three degrees positive. The standard zero-balanced hypergeometric expansion also gives counterexamples at every positive noninteger central degree, for shifts sufficiently close to one. For each fixed admissible degree and shift, the Turánian is positive near both ends of 0<y<1; hence the explicit counterexample lies between at least two interior zeros.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24413788](https://doi.org/10.5281/zenodo.24413788)
- Concept DOI: [https://doi.org/10.5281/zenodo.24413787](https://doi.org/10.5281/zenodo.24413787)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [karp-sf21-legendre-turan](https://mathesis-omega-research.apps.chrono-ai.fun/papers/karp-sf21-legendre-turan?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A rational counterexample to Karp's fractional-degree Legendre Turán conjecture. Mathesis, version 2. https://doi.org/10.5281/zenodo.24413788

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b8d708b1b89112061f30f218f031c1bf3672ebd8/D5/S3/Analytic/GaussZeroBalanced/FractionalLegendreTuran.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b8d708b1b89112061f30f218f031c1bf3672ebd8/D5/S3/Analytic/GaussZeroBalanced/FractionalLegendreTuran.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b8d708b1b89112061f30f218f031c1bf3672ebd8/D5/S3/Analytic/GaussZeroBalanced/FractionalLegendreTuran.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b8d708b1b89112061f30f218f031c1bf3672ebd8/D5/S3/Analytic/GaussZeroBalanced/FractionalLegendreTuran.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b8d708b1b89112061f30f218f031c1bf3672ebd8/D5/S3/Analytic/GaussZeroBalanced/FractionalLegendreTuran.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b8d708b1b89112061f30f218f031c1bf3672ebd8/D5/S3/Analytic/GaussZeroBalanced/FractionalLegendreTuran.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/b8d708b1b89112061f30f218f031c1bf3672ebd8/D5/S3/Analytic/GaussZeroBalanced/FractionalLegendreTuran.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
