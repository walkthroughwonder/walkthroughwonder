# Walkthrough Wonder — Math & Science

Formal results, reproducible computation, interactive experiments, and
exploratory ideas—clearly labeled by evidence.

I work where discrete mathematics, formal verification, computation, and
interactive scientific media meet. This page is a map of the public work;
each linked repository remains the canonical source for its code, evidence,
limitations, and citation details.

> **Evidence policy.** `LEAN-CHECKED` means verified relative to the encoded
> definitions. `BOUNDED COMPUTATION` means exhaustive only over the stated
> finite range. `AUDIT` is not an end-to-end proof. `EXPLORATORY` marks ideas,
> metrics, or interpretations that are not established physical results.
> Nothing here should be read as peer reviewed unless explicitly stated.

## Featured formal result

### The Discrete Jacobian Program

An explicit finite graph-rewriting witness in which application-level local
inverse data does not prevent a global state collision. The public release
combines a Lean-checked core construction with reproducible bounded searches
and clearly separated interpretation.

`LEAN-CHECKED CORE` · `BOUNDED COMPUTATION` · `REPRODUCIBLE` · `RESEARCH DRAFT`

[Source](https://github.com/walkthroughwonder/discrete-jacobian) ·
[Lean witness](https://github.com/walkthroughwonder/discrete-jacobian/blob/main/lean/SpliceCollision.lean) ·
[Interactive guide](https://edwinrosero.com/research/) ·
[Archived release](https://doi.org/10.5281/zenodo.21630926)

## Audits and reproducible computation

### Erdős #730 Verification Audit

An AI-assisted human audit of a proposed solution to Erdős #730, combining
line-by-line rederivation with reproducible finite checks. The repository
records 196 explicitly checked new equal-radical pairs and states the limits
of the audit directly.

`HUMAN + MACHINE AUDIT` · `REPRODUCIBLE` · `NO END-TO-END FORMAL PROOF`

[Source](https://github.com/walkthroughwonder/erdos-730-verification) ·
[Auditor's verdict](https://github.com/walkthroughwonder/erdos-730-verification/blob/main/VERDICT.md) ·
[Verifier](https://github.com/walkthroughwonder/erdos-730-verification/blob/main/verify_730.py)

## Open mathematics

### Erdős #872: Open Computational Investigation

A transparent investigation that retracts its invalid v3 claim, reports an
exhaustive obstruction inside its isolated \(K_5\) model, and leaves full T2
reachability open.

`OPEN PROBLEM` · `BOUNDED COMPUTATION` · `RETRACTION DISCLOSED` · `MIT`

[Source](https://github.com/walkthroughwonder/erdos-872) ·
[Retraction](https://github.com/walkthroughwonder/erdos-872/blob/main/RETRACTION.md) ·
[Current findings](https://github.com/walkthroughwonder/erdos-872/blob/main/docs/v4_findings.md)

The Lean **statement** of Erdős #872 was
[merged upstream in Formal Conjectures PR #4226](https://github.com/google-deepmind/formal-conjectures/pull/4226).
This is a formalized statement, not a proof.

## Interactive experiments

### Topological Light Propagation

An interactive multiway-system explorer with causal, branchial, and spacetime
views. Its physics-inspired metrics are exploratory visualization tools, not
validated physical observables.

`INTERACTIVE EXPERIMENT` · `EXPLORATORY METRICS` · `MIT`

[Source](https://github.com/walkthroughwonder/topological-light-propagation) ·
[Live explorer](https://edwinrosero.com/research/app/)

## Exploratory frameworks

### Temporal Expansion After Spatial Saturation

A conditional research program about redirecting search from spatial to
modeled temporal novelty. It includes two elementary Lean-checked bounds and
keeps its broader conjectures explicitly unformalized.

`CONDITIONAL FRAMEWORK` · `2 LEAN-CHECKED LEMMAS` · `EXPLORATORY`

[Source](https://github.com/walkthroughwonder/temporal-expansion-after-spatial-saturation) ·
[Manuscript](https://github.com/walkthroughwonder/temporal-expansion-after-spatial-saturation/blob/main/manuscript.md) ·
[Lean companion](https://github.com/walkthroughwonder/temporal-expansion-after-spatial-saturation/blob/main/TemporalExpansion.lean)

## Science-inspired engineering

### Fringe

A released photonic synthesizer that turns a real-time FDTD wave-field
simulation into sound. It is presented here as creative engineering, not as
research evidence.

`ENGINEERING` · `RELEASED v1.1.0` · `GPL-3.0`

[Source](https://github.com/walkthroughwonder/fringe-plugin) ·
[Release](https://github.com/walkthroughwonder/fringe-plugin/releases/tag/v1.1.0)

## Negatives / methods (HOLD · never CLAIM_3)

Honest sealed negatives from the observer 3+1 / dim-preservation line. HOLD. Never CLAIM_3. No mint.

`HOLD` · `NEVER CLAIM_3` · `NO MINT`

[Index](notes/negatives/)

- [Dual Order: firing order is not spatial dimension](notes/negatives/dual-order-firing-order-is-not-spatial-dimension.md) — If “dimension” flips when you only change oldest-vs-newest firing, you measured a clock, not space.
- [U-lock cannot unique at 3](notes/negatives/u-lock-cannot-unique-at-3.md) — Under the locked U, dimension 1 steals the G minimum; we refuse to redefine U to force a 3.

## Methods and disclosure

- Claims are labeled by the strongest public evidence currently available.
- Formal verification establishes consequences of encoded definitions; it
  does not by itself establish a physical model or empirical law.
- Bounded searches report their carrier and limits rather than implying an
  asymptotic theorem.
- Retracted or superseded claims remain visible with correction notices.
- The work uses AI-assisted research and software workflows. Reproducible
  artifacts and human-readable limitations are published so results can be
  checked, challenged, and improved.

Corrections and reproducibility reports are welcome in the relevant project's
GitHub issues.

---

© 2026 Edwin Rosero. This profile text is licensed under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
