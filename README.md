# Ramanujan–Selberg proof audit
## Note
I am not a math expert, this repo needs good eyes to review the reconstruction. This is just an attempt to reconstruct the proof from lean and uses excessive ai.
------

This project reconstructs the Lean theorem `Results.ramanujan_selberg` in standard mathematical language and compares its six clauses with the published Ramanujan and Selberg statements. The audit uses the [pinned Lean source](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Main.lean#L127-L130).

The bottom-up breakdown covers 30 parts. Each part has an `implementation.md` with the mathematical reconstruction and original Lean source links, and a `descrepancies.md` with findings and their effects on later steps.

## Where to start

- [STATUS.md](STATUS.md) summarizes the six branches and their remaining checks.
- [DEFINITIONS.md](DEFINITIONS.md) gives the published mathematical statements used for comparison.
- [REFERENCES.md](REFERENCES.md) links to the Lean declarations and external literature.
- [DEPENDENCIES.md](breakdown/DEPENDENCIES.md) lists the parts in prerequisite order. [DEPENDENCY_GRAPH.md](breakdown/DEPENDENCY_GRAPH.md) shows the main proof routes.
- [DESCREPANCIES.md](DESCREPANCIES.md) records the confirmed scope mismatch and open items, with links to the individual findings.

## Audit scope

The breakdown checks the source and its mathematical interpretation. The principal-level Selberg bound follows from the stated Lean Laplace clause through the rank-two comparison documented in the audit. Independent validation of the full transitive proof remains open. Lean was not rerun as part of this audit.

## AI assistance

The construction of this audit, including the source tracing, mathematical reconstructions and documentation, was done with the help of AI.

### note
it looks like github have a little problem with parsing math formulaes, i am using "Markdown Preview Enhanced" extension in vs code by the way, if anyone needs it.
