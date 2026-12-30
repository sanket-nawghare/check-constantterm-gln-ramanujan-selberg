# Provisional dependency graph

An arrow runs from a prerequisite toward the part that uses it. Read in that direction, starting with the prerequisites at the bottom. This graph groups the main routes from the [reference audit](../REFERENCES.md). The [detailed dependency inventory](DEPENDENCIES.md) links the individual parts in prerequisite order.

```mermaid
flowchart BT
    Transfers["L02 · Exact and adelic transfers"]
    Global["L01 · Global datum and temperedness"]
    Local["L03 · Satake and local temperedness comparisons"]
    Infinity["L04 · Archimedean comparisons"]
    Laplace["L05 · Half-integrality, unramified bound and Maass comparison"]
    Haar["L06 · Local compactness and Haar existence"]
    Classical["L07 · Spectrum, Casimir and classical comparisons"]

    A["A · Model Ramanujan"]
    B["B · Eigenforms over a field"]
    C["C · Archimedean components"]
    D["D · Principal-level Laplace bound"]
    E["E · Haar measure on SLₙ"]
    G["G · Classical Selberg bounds"]
    Result["Ramanujan–Selberg declaration"]

    Transfers --> Global
    Transfers --> B
    Transfers --> Laplace
    Transfers --> Classical
    Global --> A
    Global --> B
    Local --> A
    Local --> B
    A --> C
    Infinity --> C
    Laplace --> D
    Haar --> E
    Classical --> G
    A --> Result
    B --> Result
    C --> Result
    D --> Result
    E --> Result
    G --> Result
```

“Local temperedness comparisons” groups separate results. A uses the Satake comparison, while B also uses the Casselman and segment criteria. An arrow can summarize a route through several declarations. The graph maps the source argument, so equivalence with the published statements remains a validation check.

## First branch to validate · Haar measure

```mermaid
flowchart BT
    K["Local compactness of the base fields"]
    Matrix["Local compactness of the finite-dimensional matrix space and GLₙ"]
    Determinant["Continuity of determinant"]
    Kernel["Determinant-one subgroup is closed and locally compact"]
    Haar["Haar existence theorem"]
    E["E · Haar measure on SLₙ"]

    K --> Matrix
    Matrix --> Kernel
    Determinant --> Kernel
    Kernel --> E
    Haar --> E
```
