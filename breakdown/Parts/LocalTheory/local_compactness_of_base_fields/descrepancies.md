# Discrepancy record · Local compactness of the base fields

[Mathematical reconstruction](implementation.md)

**Finding** · No discrepancy found in this part.

| Check | Assessment |
| --- | --- |
| Coverage of finite places | The Lean height-one prime index of the ring of integers gives the nonzero prime ideals used to define the finite completions of a number field. |
| Completion topology | The valuation norm on the Lean completion matches the topology of the usual finite-place completion. |
| Compactness argument | The residue-class representatives give finite covers at every positive radius. Closedness and completeness yield compactness of the valuation ring, whose additive translates supply compact neighborhoods. The source uses the same ingredients. |
| Archimedean inputs | The usual topologies of the real and complex fields meet the local compactness and Hausdorff hypotheses of the Haar branch. |

**Effect on the parent** · The finite matrix-space part can use local compactness of each base field without an extra restriction arising from this check. No inherited finding was identified here.

**Verification scope** · This is a mathematical comparison of the pinned source and standard local-field theory. Lean elaboration and typeclass selection were not rerun.
