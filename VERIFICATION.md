# Exact verification companion

This archive accompanies the exact 15-page unrefereed paper, *Exact deterministic GHZ advantage on cubic helper networks*, Ali Reza Motavalli.

The source-only fresh closure completed all eleven Lean modules with strict compilation (`-DwarningAsError=true`) and separate `leanchecker -v` native-kernel replay; single-worker replay in dependency order. Lean 4.34.1, upstream compiler commit 5045d0056413266e57c625dcd7c365b10e377c52; Mathlib commit d13f23b723b8a846827a245b89c10fc7d3f11612. The local precompiled dependency library was reused. No new toolchain or package installed, no `sorry` or custom axiom in the eleven source modules. Exact logs included; all printed principal declarations depend only on standard `propext`, `Classical.choice` and/or `Quot.sound`. Ordinary kernel `decide`, not `native_decide`, checks the finite Petersen tables.

| Module | Actual checked scope |
|---|---|
| CycleComplementRates | Exact base arbitrary-rational count constraints, primal/dual scalar rate agreement, strict simplex price gap. |
| CycleComplementCounting | Actual cyclic translation transitivity over ZMod n, strict edge cardinality of proper nonempty induced vertex subsets, paired intersection bound. |
| CycleComplementActualLP | Every actual H,T subset of ZMod n (T proper), exact unweighted omniscience feasibility. |
| WeightedComplementRates | Exact arbitrary-rational weighted count inequalities, exact weighted rate identity, coherent time-sharing algebra and low-regime gap. |
| WeightedComplementActualLP | Every actual H,T subset of ZMod n, weighted capacity constraints in the low regime. |
| WeightedComplementPhase | Exact piecewise rate expressions and positive gap iff condition, including c=0/w=0. |
| PetersenFlowCertificate | Actual concrete 30-row, 27-column binary constraint matrix left inverse, pinned kernel zero, local Pauli label commutation and injection. |
| PetersenActualKernel | Actual full unpinned row-difference/kernel theorem and every nontrivial cut of the exact Petersen edge list. |
| GenericInsertionKernel | Abstract field/module lemma for the actual four split-edge constraints and connecting direction: normalized insertion limit has constants-only kernel if old constraints do and three relevant directions are independent. |
| GenericInsertionSpecialization | Actual matrix polynomial determinant nonzero specialization at a nonzero point of an infinite field, with finitely many additional nonzero-at-limit coordinate polynomial constraints. |
| GroupedComplementHigh | Exact rational grouped fractional cover, high-inner coefficient sign and proper, singleton and all-helper subset slack inequalities. |

The actual full theorem combining Tutte's prior graph construction, generic cycle-coordinate selection, divergence-free perturbation, integer reduction, prime transfer, Hilbert-space Pauli/teleportation protocol, information-theoretic converse and zero-error omniscience is a written proof with cited external inputs. These facts are NOT claimed as fully formalized by the above lemmas. The general cubic theorem is mathematical written induction, not inferred from finite checks. Section 6.1 polynomial finite-field certificate algorithm and ideal prime-qudit quadratic-phase implementation are written proofs; construct_cubic_certificate.py verifies deterministic modular algorithm examples, not the universal complexity proof. Section 9 graph incidence bounds and PIN/physical theorem are written; GroupedComplementHigh verifies the exact rational reductions.

Reproducibility: set LEAN_BIN and MATHLIB_ROOT to an existing pinned toolchain and compiled Mathlib as above and execute lean/replay.sh. For the Python arithmetic checks, run each checks/*.py with Python 3 (standard library only; no packages or floating arithmetic used). Compare output to its same-basename included .log. The generalized Petersen and core stress checks use deterministic pseudorandom finite-field assignments but every reported success is an exact modular rank check; they are examples/diagnostics, not a universal inference. The actual binary Petersen verifier uses explicit vectors and exact row-combination certificates. The cycle and weighted phase regressions cover n=3 through 9, including zero capacities. The generated PDF used existing cached Tectonic; no external assets or generated figures are needed.
