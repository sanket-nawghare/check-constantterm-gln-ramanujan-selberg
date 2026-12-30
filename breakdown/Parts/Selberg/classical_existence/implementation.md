# Nonzero classical eigenform existence

**Prerequisites** · [Classical Hecke comparison](../classical_hecke/implementation.md) · [Cuspidal realization](../../AutomorphicForms/cuspidal_spectrum/implementation.md)

For the prescribed weights, the argument chooses a rank-two dihedral Galois representation with compatible archimedean signs. It applies the Artin comparison to obtain an attached cuspidal representation, selects a nonzero vector of the indicated weight and level, and descends it to a simultaneous eigenform. The selected existence clause keeps the nonzero eigenform witness. It projects from the quarter construction even though the separate endpoint theorem is a sibling clause.

**Sources** · [Nonzero eigenform condition](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31026-L31035) · [Dihedral and sign input](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/EigenvalueQuarter/Dihedral.lean#L7-L11) · [Back construction and nonemptiness](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/EigenvalueQuarter/Main.lean#L71-L89) · [Selected existence field](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/ClassicalForms/Main.lean#L39-L45)

[Discrepancy record](descrepancies.md)
