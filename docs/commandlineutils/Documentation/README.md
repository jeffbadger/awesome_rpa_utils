# CommandLineUtils Documentation

[Find a method](../../../CrossReference.md#commandlineutils) · [Exact signatures](../README.md#methods) · [Notes about the whole component](../README.md#notes--caveats)

An example for every method on the `CommandLineUtils` component, with its limits. The pages follow the groups of the
[README](../README.md).

- [Run](Run.md) — run a program or a shell command and get its output, the rules of `allowedPrograms`, timeouts, and output that is missing
- [Elevated](Elevated.md) — run a program with admin rights
- [Fire and Forget](FireAndForget.md) — start a program without waiting for it

All examples assume a `CommandLineUtils` instance named `cmd`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var cmd = new CommandLineUtils();`). `Logger` stands for your own log.
