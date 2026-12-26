# Exact deterministic GHZ advantage on cubic helper networks

**Revision of 26 December 2026.** The stress criterion is identified with the generic rigidity representation of [Develin, Martin and Reiner](https://arxiv.org/pdf/math/0503050). The paper proves independence for simple three-edge-connected cubic graphs, with balanced flow directions. Nilsson’s three-recipient case remains credited.

Balanced parallel flows and measured-key phase boundaries

**Ali Reza Motavalli** · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X) · Unrefereed preprint · 26 December 2026

[Read the paper (PDF)](RelayRigidity.pdf) · [LaTeX source](RelayRigidity.tex) · [Reproducibility archive](RelayRigidity-source-and-checks.zip) · [Verification scope](VERIFICATION.md)

## Main results

This preprint gives exact deterministic GHZ and separately measured private-bit secret-key rates for cycle and simple three-edge-connected cubic helper networks, including nonnegative spanning mixtures. It establishes a rational balanced parallel-flow rigidity certificate if and only if a simple connected cubic graph is three-edge-connected, and a deterministic construction over a prime field of size below ten times the vertex count using O(n^5) field operations. A certified cubic network has an exact coherent parity-support protocol, including an explicit non-Hamiltonian binary Petersen example. Grouped sparse spokes give an exact high-inner-capacity phase with arbitrary nonempty recipient groups. All-field tensor-restriction and asymptotic spectral comparisons are stated separately from deterministic LOCC.

The comparison is with independently measured private bits, not unrestricted quantum key agreement. The exact rate formulas apply to the stated inventory classes, and the relative gap vanishes as the recipient count grows. The grouped result covers the high-inner regime, not the full unequal-group weighted phase diagram. The qudit gate counts are ideal, not noisy-device or binary-synthesis claims. The three-recipient weighted example and prior coherent network-coding and graph-generation inputs are credited in the paper.

## Verification

The supplied archive contains the exact PDF and TeX, 11 Lean 4.34.1 modules, fresh strict compilation and separate native-kernel replay receipts, and exact finite arithmetic and binary/modular rank checks. The verification map distinguishes the verified combinatorial and algebraic statements from the written Hilbert-space, entropy, graph-generation and finite-field induction assembly. No full end-to-end formalization is asserted. The manuscript underwent iterative mathematical and editorial AI critique from Google Gemini; this is not independent human peer review or a proof certificate.

## Contribution and disclosure

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies.

**AI assistance.**  OpenAI tools assisted mathematical development, formalization, exact computation and drafting. Google Gemini assisted mathematical critique and refinement, including the direct binary spoke-only construction and grouped sparse-spoke extension.

Original material is proposed for publication under CC BY 4.0; external dependencies retain their own licenses. See [LICENSE](LICENSE).

## Revision record

OpenAI Codex assisted with the citation review, editing and typesetting of this revision. The [revision record](REVISION-2026-12-26.md) distinguishes these edits from the earlier proof checks. The original contribution disclosures remain in the manuscripts.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
