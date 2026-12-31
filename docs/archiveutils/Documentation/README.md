# ArchiveUtils Documentation

[Find a method](../../../CrossReference.md#archiveutils) · [Exact signatures](../README.md)

Real-world usage examples for every method on the `ArchiveUtils` component, and the limits
of the methods that have them.

- [Create and extract](CreateExtract.md) — creating a ZIP archive and extracting one back, with or without a password
- [Extraction safety](ExtractionSafety.md) — what the extract methods refuse and why, the limits, and what happens when one fails
- [Inspect](Inspect.md) — listing contents and reading summary metadata before extracting
- [Validate](Validate.md) — CRC-32 verification and encrypted-entry detection
- [Diagnostic bundles](DiagnosticBundles.md) — zipping up files for a failure/diagnostic bundle
- [Update and merge](UpdateMerge.md) — adding, replacing, removing and renaming entries, and merging two archives

All examples assume an `ArchiveUtils` instance named `az`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var az = new ArchiveUtils();`).
