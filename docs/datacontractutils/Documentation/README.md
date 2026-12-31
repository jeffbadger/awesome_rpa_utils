# DataContractUtils Documentation

- [Properties](Properties.md) — where the definitions come from, and the limits of the contract
- [Initialization](Initialization.md) — preload definitions or build a schema programmatically
- [Set](Set.md) — strict runtime updates and bulk mapping
- [Get](Get.md) — typed retrieval and missing/type-mismatch behavior
- [Query](Query.md) — which items exist, the phase of the contract, and redacted diagnostics
- [Reset](Reset.md) — reuse definitions across transactions
- [Validation](Validation.md) — must-have-value checks

All examples assume a `DataContractUtils` instance named `bag`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var bag = new DataContractUtils();`).
