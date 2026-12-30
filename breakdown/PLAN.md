# Ramanujan–Selberg proof validation plan

Determine whether the existing Lean argument establishes the [published Ramanujan and Selberg statements](../DEFINITIONS.md). Split the [reference inventory](../REFERENCES.md) into individual results, constructions and comparison lemmas. Reconstruct each part in standard mathematical language, check whether its inference carries over, and record any mismatch or missing bridge. Use the [audit ledger](../STATUS.md) for the open questions already identified.

## Bottom-up order

Start with the prerequisites of the part under review. If a part depends on another part, write and check the prerequisite and its discrepancy file first. Apply the same rule recursively until reaching a standard result with a checked source or a part whose argument can be reconstructed directly. Reuse a prerequisite once it has its own pair of Markdown files. If a prerequisite remains open, carry the relevant uncertainty into the parent and continue with other available prerequisites.

Use the provisional [dependency graph](DEPENDENCY_GRAPH.md) to choose where to start. Build the detailed [dependency file](DEPENDENCIES.md) later, once the part files and their direct relationships have been checked. While working, record the prerequisites needed by each part in that part’s Markdown file.

## One folder per part

- Give each Markdown part one mathematical job and a stable ID. Link to the existing Lean module at the audited commit, with the declaration name and line range. Link to the specific external theorem, section or page when one is used. One source may support multiple parts.
- State what Lean proves and translate the claim into standard definitions and notation, with explicit objects, quantifiers, hypotheses, normalizations and conclusion. Write out the mathematical proof or construction, following the source closely enough to identify which result justifies each step.
- Evaluate the translation and the argument separately. For the translation, check which implications hold between the Lean and standard statements, including whether the Lean hypotheses cover every intended case. For the argument, check that each dependency applies under the stated hypotheses and supplies the conclusion used in the next step.
- Make each Markdown file readable independently. Define the local notation and state the consequences it needs from other parts. Link to their files for proofs and shared definitions. Keep a single home for each shared result, and flag any apparent circular dependency.
- Give each part its own named folder. Put the mathematical reconstruction and links to the existing Lean declarations in `implementation.md`. Put the findings and the scope checked in `descrepancies.md`, including when the checks found no discrepancy or are still pending. Cross-link the two files.
- Give each finding a stable ID and classify it as a confirmed mismatch or an open comparison. Record the pinned Lean location, the corresponding mathematical statement, the exact difference or missing evidence, and the conclusion that could be affected. Include a counterexample or failed implication when one can be established. Preserve any additional hypotheses explicitly in the reconstruction.

## Carrying findings upward

When checking a parent, read the discrepancy files of the prerequisites it actually uses. For each relevant finding, link to the original finding ID in the parent’s discrepancy file and name the exact inference or conclusion it affects.

- **Blocks the inference** when the required premise has not been established or conflicts with the prerequisite’s actual conclusion.
- **Limits the conclusion** when the parent can still be proved with an extra hypothesis, a narrower domain or a different normalization. State that restricted conclusion explicitly.
- **No effect on this inference** when the parent uses a result outside the scope of the discrepancy, supplies the missing hypothesis independently, or proves a bridge that resolves the mismatch. Record why.

Apply the same check at each higher layer through the final assembly. Keep the evidence at the original finding and put the effect at the point where it matters. If the same finding reaches a parent by multiple routes, use one entry with links to the affected inferences. Carry an open comparison forward as uncertainty until evidence settles it.

## Recommended folder structure

```text
breakdown/
├── PLAN.md
├── DEPENDENCY_GRAPH.md                # Provisional map of the main proof routes
├── DEPENDENCIES.md                    # Placeholder for the later detailed inventory
├── STATUS.md                          # Breakdown progress and pending checks
└── Parts/                            # Mathematical reconstructions and validation
    ├── LocalTheory/
    │   ├── local_compactness_of_base_fields/
    │   │   ├── implementation.md
    │   │   └── descrepancies.md
    │   ├── haar_measure/
    │   ├── satake_parameters/
    │   ├── casselman_criterion/
    │   └── archimedean_temperedness/
    ├── AutomorphicForms/
    │   ├── restricted_tensor_product/
    │   ├── cuspidal_spectrum/
    │   ├── eigenforms/
    │   └── archimedean_components/
    ├── Functoriality/
    │   ├── Transfers/
    │   │   ├── exact_transfers/
    │   │   └── adelic_transfer_comparison/
    │   └── LanglandsGroup/
    │       ├── datum_construction/
    │       ├── finite_compatibility/
    │       └── archimedean_compatibility/
    ├── Ramanujan/
    │   ├── model_comparison/
    │   ├── global_temperedness/
    │   └── unramified_bound/
    ├── Selberg/
    │   ├── casimir_laplacian/
    │   ├── principal_congruence_levels/
    │   ├── classical_maass_forms/
    │   ├── classical_hecke/
    │   ├── classical_existence/
    │   └── weight_zero_bound/
    └── Assembly/
        └── ramanujan_selberg/
```

The tree expands the first prerequisite folder. Every part folder contains the same two Markdown files. Split larger entries when their inputs have different hypotheses, sources or reusable conclusions. For example, the unramified bound in the Gaussian model and its comparison to adelic Hecke data are separate parts if either is needed independently. The assembly connects the parts back to the six clauses of `Results.ramanujan_selberg`.

## Work sequence and review checkpoints

1. **Start with local compactness of the base fields.** Write `implementation.md` and `descrepancies.md` in `Parts/LocalTheory/local_compactness_of_base_fields/` first. Check the finite completions, `ℝ` and `ℂ`, and document any effect on the matrix-space prerequisite. Start the progress ledger and stop for review of this first pair.
2. **Work upward one group at a time.** Follow the pinned Lean declarations down to the prerequisites of the next group. Write and check each child pair before its parent pair. Record inherited effects at the parent, update the ledger and stop after each agreed group.
3. **Consolidate and check the assembly.** Build the detailed dependency inventory from the completed part files, preserving any open edges. Connect the six clauses to their mathematical reconstructions and state exactly which published conclusions follow. Check all-place temperedness, including ramified places, and the classical weight-zero claim at every principal congruence level. In the assembly’s companion file, trace each relevant finding to the final claim it affects. Reconcile the ledger and stop for final review.

## Progress ledger

`breakdown/STATUS.md` will use one row per part. It will link to both Markdown files and the existing Lean declaration, record branch coverage and source IDs, and list direct dependency IDs. It will track reconstruction separately from statement alignment, argument validation, and the effect of open or confirmed findings.

| Part ID and source links | Branches and sources | Dependencies | Reconstruction | Statement alignment | Argument validation | Open item and next check |
| --- | --- | --- | --- | --- | --- | --- |
| `local.base-field-compactness` | E, L06 | Topological instances for the finite, real and complex base fields | Pending | Pending | Pending | Check the local compactness inputs and record any effect on the matrix-space argument. |

Record the evidence behind each conclusion. Keep a missing hypothesis open until a linked part supplies it. Track any existing formal checking evidence separately from the mathematical assessment, since formal checking establishes the stated Lean proposition and the reconstruction tests its relation to the published claim. The top-level [audit status](../STATUS.md) remains the entry point for overall proof coverage.

**Current checkpoint** — The planned tree has paired Markdown files through the final assembly. See [STATUS.md](STATUS.md) for the checks completed and [DEPENDENCIES.md](DEPENDENCIES.md) for the prerequisite order. The [root register](../DESCREPANCIES.md) tracks the remaining mathematical questions.
