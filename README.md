# Math Discoveries

Machine-checked **Lean 4** (primarily v4.35.0 + Mathlib, alongside zero-Mathlib pure-core projects) formalizations from AI systems built and directed by **Tyler B. Hughes** (Independent Researcher, United States).

**At a Glance:** **255 published Lean 4-checked results** (unrefereed) · **255 original public Lean 4 repositories** · **89 [Palomar Registry](https://palomar-registry.org/) entries** · **31 plain-English proof walkthroughs** · **47 Wolfram MathWorld citations** across 42 results · **34 OEIS citations** across 16 results.

- **Catalog, Topics & Preprints:** [mathdiscoveries.org](https://mathdiscoveries.org)
- **Plain-English Walkthroughs:** [mathdiscoveries.org/?has=walkthrough](https://mathdiscoveries.org/?has=walkthrough)
- **Interactive Proof Blueprints:** [mathdiscoveries.org/blueprints](https://mathdiscoveries.org/blueprints)
- **Methodology & Standards:** [mathdiscoveries.org/mission](https://mathdiscoveries.org/mission)

> **Verification Scope & Review Status:** Lean proofs in these repositories are mechanically checked in the pure Lean 4 kernel (`0 sorry`, `0 native_decide`, standard axioms `propext`, `Classical.choice`, and `Quot.sound` only) and audited by independent external kernels (`nanoda` and `con-ron`) in CI. Where a paper also relies on external computational certificates or written arguments alongside Lean, the exact scope and claim counts are documented on each result page and in `formalization.yaml`. Mechanical checking verifies logical validity relative to the stated Lean definitions; it does **not** constitute human peer review or an exhaustive literature check. No human mathematician has yet refereed these proofs.

---

## Selected Formalizations

| Repository | Mathematical Result | Topic | Companion Page |
|---|---|---|---|
| [`cheese-cut`](https://github.com/mathdiscoveries/cheese-cut) | Exact maximum unit cubes cut by a plane in $[0, n]^3$: $m(n) = \lfloor (9n^2 + 4n - 17)/4 \rfloor$ for every $n \ge 3$ | Discrete Geometry | [Result](https://mathdiscoveries.org/results/cheese-cut) |
| [`strong-dirac`](https://github.com/mathdiscoveries/strong-dirac) | Strong Dirac counterexamples for all $n \ge 8$ and infinite refutation of Grünbaum's 2010 conjecture | Discrete Geometry | [Result](https://mathdiscoveries.org/results/few-lines-through-every-point) |
| [`tuza-triangle-cover`](https://github.com/mathdiscoveries/tuza-triangle-cover) | Universal $81/29$ upper bound for Tuza's triangle-cover conjecture | Graph Theory | [Result](https://mathdiscoveries.org/results/tuza-triangle-cover) |
| [`pattern-poset-not-sperner`](https://github.com/mathdiscoveries/pattern-poset-not-sperner) | Refutation of McNamara–Steingrímsson Question 9.5 and exact-deficiency downsets in the permutation pattern poset | Combinatorics | [Result](https://mathdiscoveries.org/results/pattern-poset-not-sperner) |
| [`giuga-conjecture-counterexample`](https://github.com/mathdiscoveries/giuga-conjecture-counterexample) | Lower bound proving any counterexample to Giuga's conjecture has $\ge 8{,}138$ prime factors and exceeds $10^{40747}$ | Number Theory | [Result](https://mathdiscoveries.org/results/giuga) |
| [`matroid-reconstruction-fails`](https://github.com/mathdiscoveries/matroid-reconstruction-fails) | Refutation of Oxley Problem 15.4.3 on matroid reconstruction from single-element deletions and contractions | Combinatorics | [Result](https://mathdiscoveries.org/results/matroid-reconstruction-fails) |

Browse all 255 published results by topic, interactive proof blueprints, walkthroughs, and verification archives at [mathdiscoveries.org](https://mathdiscoveries.org).

---

## Repository Structure

Each theorem repository follows a uniform, reproducible layout compatible with independent mechanical comparison:

- **`Challenge.lean`** — Self-contained statement interface declaring the mathematical definitions and theorem types under verification (`sorry`-stubbed targets only, kept concise for independent inspection).
- **`Solution.lean`** and library modules — Complete pure-kernel Lean 4 proofs realizing every theorem declared in `Challenge.lean` without `sorry`, `native_decide`, or non-standard axioms.
- **`comparator.json`** — Machine-readable list of compared theorem names and permitted axioms checked by `lake comparator` and external kernels (`nanoda` and `con-ron`) in `.github/workflows/palomar-preflight.yml`.
- **`formalization.yaml`**, **`CITATION.cff`**, **`.zenodo.json`** — Archival metadata, scope documentation, and citation records.

### Local Reproduction

Every repository can be checked locally using standard Lean 4 tooling (`elan` / `lake`):

```sh
git clone https://github.com/mathdiscoveries/<repo>.git
cd <repo>
lake exe cache get   # for Mathlib-backed repositories
lake build Challenge Solution
```

---

## Notes & Licensing

- All original theorem repositories are released under the **Apache-2.0** license (`LICENSE`).
- `last-digit-collatz` is an archived, superseded snapshot renamed to [`the-ouroboros-conjecture`](https://github.com/mathdiscoveries/the-ouroboros-conjecture).
- `lean-pool` is an upstream fork of `LeanPool/lean-pool` (not an original theorem repository).
