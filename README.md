# A Sublinear Upper Bound for the Prolonger-First Primitive-Set Saturation Game (Disproof of Erdős Problem #872, Part (i))

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25177755.svg)](https://doi.org/10.5281/zenodo.25177755)
[![Lean 4](https://img.shields.io/badge/Lean%204-Verified%20(0%20sorry)-brightgreen)](lean/Erdos872.erdos_872.parts.i.lean)
[![CI Check](https://img.shields.io/badge/LeftToSolve-check%20SUCCESS-brightgreen)](https://github.com/lefttosolve2/open-math-agents/pull/285070)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

A complete, formally verified **disproof** in Lean 4 of **Erdős Problem #872, Part (i)**, proving that the Prolonger-first minimax length $L(n)$ of the primitive-set saturation game on $\{2,\ldots,n\}$ satisfies $L(n) = o(n)$.

## Main Theorem

For every integer $K \ge 2$, there exists an explicit threshold $N_K$ such that for every $n \ge N_K$,

$$K \cdot L(n) \le 8n.$$

In particular, $L(n) = o(n)$ as $n \to \infty$, refuting $\exists \varepsilon > 0,\; \forall^{\infty} n,\; L(n) \ge \varepsilon n$.

## Repository Contents

- **Paper (PDF):** [`paper/Erdos872_paper.pdf`](paper/Erdos872_paper.pdf) — 6-page AMS-formatted paper authored by **Raditya Muhyidin Wijaya**, synchronized with the Lean 4 proof.
- **LaTeX Source:** [`paper/Erdos872_paper.tex`](paper/Erdos872_paper.tex) — standalone `amsart` LaTeX source.
- **Lean 4 Proof:** [`lean/Erdos872.erdos_872.parts.i.lean`](lean/Erdos872.erdos_872.parts.i.lean) — self-contained Lean 4 / Mathlib formal proof (`42,821` bytes, `978` lines, `0` `sorry`, `0` errors, `0` warnings).

## Formal Verification Details

- **Target Statement:** `Erdos872.erdos_872.parts.i` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures) (Apache-2.0).
- **Upstream PR:** [`lefttosolve2/open-math-agents#285070`](https://github.com/lefttosolve2/open-math-agents/pull/285070) — official GitHub Actions `check: SUCCESS`.
- **LeftToSolve API Receipt:** [`seq=94182`](https://lefttosolve.com/r/94182) (SHA-256: `747ada1c610b9a5e0a5c0e045c0993ac38ca75bda896d452b5518a02cb7a2b4f`).
- **Axioms Used:** Standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`); no `sorry`, no `native_decide`, no custom axioms.

## Methodology & Attribution

Discovered and formalized independently from scratch using a structured two-phase human-orchestrated AI reasoning workflow (`GPT-6.3 Astra`), with every step independently machine-checked by the Lean 4 kernel (`OMA.disproof`) against `google-deepmind/formal-conjectures`.

## Prior & Independent Work

Earlier discussions on the Erdős Problems forum (April–May 2026) constructed Shortener strategies giving linear upper bounds strictly below $n/2$ (such as $(23/48 + o(1))n$, formalized for `C`-respecting plays by Pommeret and completed for the full minimax game value by Ilia Pauzner in `google-deepmind/formal-conjectures#7054`, and a claimed $0.19n$ bound), addressing the strong $(1-\varepsilon)n/2$ formulation (part (ii)).

The sublinear collapse $L(n) = o(n)$ disproving part (i) was previously announced and formalized in Lean 4 via different constructions:
- **Om Buddhdev (July 24–30, 2026):** *Erdős Problem 872: the divisor-antichain game has $o(n)$ guaranteed length* ([DOI: 10.5281/zenodo.21545919](https://doi.org/10.5281/zenodo.21545919); [erdosproblems.com proof claim](https://www.erdosproblems.com/forum/thread/872/proof-claims)), using a robust envelope game with self-rough root-cone sweeping and density recursion $c_b \le c_{b+1}/2$, with an axiom-free Lean 4 formalization completed July 30, 2026 in [`xa8zz/erdos-harness`](https://github.com/xa8zz/erdos-harness/tree/97547e629bb72716c9e3ab789f9e95d40cbe3c0b/erdos-872/lean/r177_verification).
- **Mira Leung (December 1, 2026):** [`google-deepmind/formal-conjectures#8872`](https://github.com/google-deepmind/formal-conjectures/pull/8872), formalizing Buddhdev's proof against `Erdos872.erdos_872.parts.i` with an elementary covering bound.
- **sntntHb (December 3–4, 2026):** [`sntntHb/erdos-872-lean4`](https://github.com/sntntHb/erdos-872-lean4) ([DOI: 10.5281/zenodo.24775985](https://doi.org/10.5281/zenodo.24775985)), an independent Lean 4 disproof using a multi-level nested multiple-cone tree.

The proof in this repository was discovered and formalized independently and provides a markedly shorter (978-line) greedy strategy and charging-invariant proof of $L(n) = o(n)$.

## Citation

```bibtex
@misc{wijaya2026erdos872,
  title        = {A Sublinear Upper Bound for the Prolonger-First Primitive-Set Saturation Game (Disproof of Erdős Problem #872, Part (i)): A Formally Verified Proof in Lean 4},
  author       = {Wijaya, Raditya Muhyidin},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25177755},
  url          = {https://doi.org/10.5281/zenodo.25177755},
  note         = {Lean 4 formal verification against google-deepmind/formal-conjectures (PR lefttosolve2/open-math-agents\#285070)}
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE), consistent with `google-deepmind/formal-conjectures` and `lefttosolve2/open-math-agents`.
