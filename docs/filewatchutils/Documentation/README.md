# FileWatchUtils Documentation

[Find a method](../../../CrossReference.md#filewatchutils) · [Exact signatures](../README.md#methods) · [Notes about the whole component](../README.md#notes--caveats)

An example for every method and event on the `FileWatchUtils` component, with its limits. The pages follow the groups of the
[README](../README.md).

- [Wait](Wait.md) — existence/deletion/change, stability, lock, and directory-pattern polling
- [Watch](Watch.md) — blocking on a native filesystem change event, and watching in the background
- [Events](Events.md) — what a background watch reports, and the rules for a handler
- [Actions](Actions.md) — atomically moving/replacing a file, and claiming a work file; crashes, special names and pipes
- [Hash](Hash.md) — hashing files to detect duplicate or unchanged inputs
- [Metadata](Metadata.md) — reading file/directory metadata as scalars or JSON

All examples assume a `FileWatchUtils` instance named `fw`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var fw = new FileWatchUtils();`). `Logger` stands for your own log.
