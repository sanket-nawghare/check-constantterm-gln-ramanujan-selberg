# Ramanujan–Selberg audit status

All 30 [implementation files](breakdown/DEPENDENCIES.md) now include an explicit mathematical formulation. The calculations distinguish deductions made here from results taken as inputs. All 30 companion records were rechecked from the leaves up and now include mathematical checks. The [discrepancy register](DESCREPANCIES.md) retains one confirmed scope difference and tracks the remaining open inputs.

**Current status** — The reference inventory and bottom-up Markdown breakdown are complete at the source level. All six Lean branches are mapped, and all 24 planned parts and six supporting parts have a mathematical reconstruction and a companion discrepancy record. Independent validation of the full mathematical proof remains open.

| Artifact | What it contains |
| --- | --- |
| [Published statements](DEFINITIONS.md) | The external mathematical formulations used for comparison. |
| [Reference inventory](REFERENCES.md) | The six Lean branches, pinned source links and literature references. |
| [Breakdown progress](breakdown/STATUS.md) | The checks, findings and effects recorded for each of the 30 parts. |
| [Dependency inventory](breakdown/DEPENDENCIES.md) and [overview graph](breakdown/DEPENDENCY_GRAPH.md) | The prerequisite order and the main paths to the final assembly. |
| [Discrepancy register](DESCREPANCIES.md) | Confirmed discrepancy, open validation items and direct links to their part records. |

## Status by proof branch

| Branch | Completed checks | Remaining validation |
| --- | --- | --- |
| A. Model Ramanujan | Traced field transport, normalized spherical Hecke data, the unramified unit-circle test and the all-place temperedness field in the model. | Verify that standard cuspidal representations with unitary central character enter the model with the same local factors and Hilbert-space coefficients. Independently justify the global datum and all-fields transfer inputs. See OPEN-RAM-01, OPEN-COEF-01, OPEN-LD-01 and OPEN-TR-01. |
| B. Eigenforms over a field | Mapped all seven fields and checked the normalization of the Jacquet inequality and the dependence of the Hecke estimate on the local norm bound. | Reconcile the maximal-parabolic and segment tests with the full local criterion. Check the imported spectral realization and Artin inputs. |
| C. Archimedean components | Traced the parameter, Petersson pairing and the weak-containment criterion on the determinant-one subgroup. | Identify the modeled component with the standard local factor and verify that the modeled coefficient is the one used by the weak-containment argument. Carries OPEN-COEF-01, OPEN-RAM-01, OPEN-LD-01 and OPEN-TR-01. |
| D. Laplace | Checked that a classical weight-zero Maass cusp eigenfunction at every principal level lifts to the rank-two Lean predicate with the same eigenvalue. D therefore implies the published bound of 1/4 as a consequence of the stated Lean theorem. | Independently justify the transfer, half-integrality and Gaussian-model inputs behind D. See OPEN-TR-01 and OPEN-GAUSS-01. |
| E. Haar measure | Checked the mathematical chain from locally compact base fields through matrix units and the closed determinant-one subgroup to standard left Haar existence. | No discrepancy found in the source-level check. Lean was not rerun. |
| G. Classical Selberg | Checked the weight-zero deduction and traced the Hecke, existence and rational comparison fields. Confirmed that the rational comparison applies to a narrower domain. | Carry SEL-LEVEL-01 into the assembly. D supplies the full principal-level comparison at the statement level. Independently check the Artin and descent inputs behind the additional existence field. See OPEN-QTR-01. |

## Confirmed discrepancy

**SEL-LEVEL-01** · G’s rational comparison requires equivariance under `Gamma0 N` with a Dirichlet character. The published conjecture includes arbitrary principal-level Maass cusp forms. A counterexample establishes that those domains differ. The [level-change calculation](breakdown/Parts/Selberg/principal_congruence_levels/descrepancies.md#mathematical-check) shows that every such eigenvalue occurs at character level $N^2$. The separate rank-two lift for D supplies the principal-level conclusion. [Original discrepancy record](breakdown/Parts/Selberg/congruence_subgroup_invariance/descrepancies.md) · [Checked lift](breakdown/Parts/Selberg/classical_maass_forms/implementation.md)

## Verification scope

- The source pass used Lean commit `2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474`. All six solution projections and the relevant source links were checked. No local Lean run or complete elaborated dependency audit was performed. Sutherland’s separate verification report records the formal checks. [Verification record](https://math.mit.edu/~drew/gln/)
- The remaining work is mathematical validation of the open inputs and model comparisons. The [discrepancy register](DESCREPANCIES.md#open-validation-items-and-downstream-effects) identifies the evidence needed and the conclusions each item affects.
