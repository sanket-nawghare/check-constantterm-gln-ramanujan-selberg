# Exact transfers over number fields

**Prerequisites** · [Field and cuspidal model comparison](../../../Ramanujan/model_comparison/implementation.md)

The exact package requires the product statement C2 over each number field and induction and base change over the extensions in its quantifiers. The proof passes from the Artin head to an admissible class of fields, uses modeled field transport to apply the product theorem, and invokes the induction and base-change result of the same head. The head is itself produced from ordinary and critical loci and auxiliary-field data. The cyclic base-change theorem can be used as a comparison for an individual cyclic case. The all-field package has substantially broader inputs and conclusions.

**Sources** · [Exact package](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/AllWeights/AutomorphicForms/Transfers/ExactStatement.lean#L4-L10) · [Construction from the Artin head](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/AllWeights/AutomorphicForms/Transfers/ExactConditional.lean#L7-L17) · [Artin head construction](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/ArtinConjecture/AllFields/EveryField/Main.lean#L10-L19)

[Discrepancy record](descrepancies.md)
