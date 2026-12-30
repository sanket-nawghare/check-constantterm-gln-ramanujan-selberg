# Adelic transfer comparison

**Prerequisites** · [Exact transfer package](../exact_transfers/implementation.md) · [Spherical Hecke comparison](../../../LocalTheory/satake_parameters/implementation.md)

The adelic comparison translates products and base change into statements on local Satake parameters at the places where those parameters are supplied. For base change it raises the parameters to the residue degree. For induction it uses the polynomial comparison and retains the cofinite qualification in its conclusion. The source rewrites the coefficient data as the corresponding local polynomials and assembles the three converted clauses. These local comparisons are narrower than unrestricted compatibility at every ramified place.

**Sources** · [Three adelic transfer predicates](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/BridgeTransfers/Equivalence.lean#L12-L19) · [Equivalence of transfer presentations](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/BridgeTransfers/Equivalence.lean#L119-L156) · [Conversion of the exact package](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/AllWeights/AutomorphicForms/Transfers/OfExact.lean#L18-L23)

[Discrepancy record](descrepancies.md)
