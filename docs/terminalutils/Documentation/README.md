# TerminalUtils Documentation

[Find a method](../../../CrossReference.md#terminalutils) · [Exact signatures](../README.md#methods) · [Before you use it](../README.md#before-you-use-it)

**A closed target window ends the robot too.** Read [Before you use it](../README.md#before-you-use-it) first.

An example for every method on the `TerminalUtils` component, with its limits. The pages follow the groups of the
[README](../README.md).

- [Start and attach](StartAndAttach.md) — start a console program, check if a console can be used, what a call does to the robot's own console, and the time limits
- [Read and capture](ReadAndCapture.md) — the cursor position, the rows as JSON, and the text of the screen
- [Wait and detect a change](WaitAndDetectChange.md) — wait for a prompt or another text, or for a change of the screen
- [Write input](WriteInput.md) — type into a console, with or without focus, and what each control character does

All examples assume a `TerminalUtils` instance named `tu`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var tu = new TerminalUtils();`). `processId` is the ID that
`StartConsoleProcess` gave, and `Logger` stands for your own log.
