# Ramanujan–Selberg reference audit plan

The audit uses the published mathematical statements in [DEFINITIONS.md](DEFINITIONS.md) as its baseline. The Lean dependency trace starts from `Results.ramanujan_selberg` at commit `2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474` of `constantterm/gln`. The [local proof reconstruction](../ramanujan_selberg_proof.pdf) identifies the declaration and its immediate inputs. The [shared chat](https://chatgpt.com/share/6b34a790-74c8-83ec-8fb2-8016043fa5f3) returned a preview without the transcript, so this plan uses the PDF as its working context.

The audit will cover all six branches of the conjunction: model Ramanujan, eigenforms over a field, archimedean components, the Laplace assertion, Haar measure on special linear groups, and the classical Selberg bound. Each stage ends with a review checkpoint. Work resumes only when you approve the next stage.

## 1. Find and trace references

- Locate the solution declaration in `Results/Main.lean` and map each proof term to the proposition it supplies. Follow the dependency chains through the definitions, lemmas, and assumptions that carry the mathematical argument. Expand shared dependencies once and record every branch that uses them.
- Identify the Lean declarations that would need to connect to each clause of the published statements in [DEFINITIONS.md](DEFINITIONS.md). Include the quantifier over all places in Ramanujan and the quantifier over congruence levels in Selberg. Record any missing comparison as an open dependency.
- Follow the global temperedness input through `H.consequences.ramanujan` and the Langlands-group construction. Likewise, trace the Satake comparison and the spectral inputs behind the classical Selberg bound. For each route, identify where the result is established, assumed, or still unverified.
- Find primary mathematical sources for the results used. Record the pinned Lean path and line, bibliographic details, and the exact theorem, section, or page when verified. Indicate whether the proof cites the source or the source was found independently to substantiate a step.
- Give every dependency a disposition. Expand mathematically substantive inputs, group routine Lean infrastructure, and document any missing source, unresolved declaration, placeholder, or axiom that affects a branch.

**Deliverable** — `REFERENCES.md`, with a reference inventory and a dependency map rooted at the six branches. Stop for review of coverage and unresolved references.

## 2. Give each reference its mathematical formulation

- Create an entry for each reference using its inventory ID. If a source supports several distinct inputs, state each result under that entry with its own locator.
- Record the objects, quantifiers, hypotheses, normalization conventions, and conclusion. Point to the corresponding Lean proposition and show how the result is applied in the proof.
- Where the formulations differ, state the comparison needed to pass between them and mark whether that comparison has been verified. Check the Lean hypotheses and conclusions against [DEFINITIONS.md](DEFINITIONS.md), including unitarity, local versus global temperedness, the normalization of Satake parameters, congruence levels, and the sign and scale of the Laplacian. Explicitly trace the weight-zero specialization that yields the `1/4` bound.

**Deliverable** — `FORMULATIONS.md`, cross-linked to `REFERENCES.md`. Stop for review of the statements and comparisons.

## 3. Reconcile what is done and what remains

- Keep a running ledger in `STATUS.md` starting in step 1 and update it at each checkpoint. Track source location, Lean dependency, mathematical formulation, and applicability as separate checks.
- For each of the six proof branches, list completed checks and open items. For every open item, name the missing evidence, the claims that depend on it, and the next check that would resolve it.
- Reconcile the ledger against the reference inventory, formulation entries, and each clause of the published baseline so every substantive dependency and required comparison has a recorded outcome or an actionable open item.

**Deliverable** — A reconciled `STATUS.md` for final review. Stop after presenting it.

## Current checkpoint

Step 1 is ready for review. The [reference inventory](REFERENCES.md) maps all six Lean branches and the [status ledger](STATUS.md) records the checks completed and the dependencies still open. Step 2 is pending approval. Step 3 follows the Step 2 review.
