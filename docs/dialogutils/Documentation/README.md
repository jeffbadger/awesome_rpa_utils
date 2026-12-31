# DialogUtils Documentation

[Find a method](../../../CrossReference.md#dialogutils) · [Exact signatures](../README.md#methods) · [Notes about the whole component](../README.md#notes--caveats)

An example for every method on the `DialogUtils` component, with its limits. The pages follow
the groups of the [README](../README.md).

- [FindAndClick](FindAndClick.md) — finding a dialog and invoking its buttons by text or ID
- [ReadText](ReadText.md) — reading a dialog's message and control text, listing and highlighting controls
- [SetValues](SetValues.md) — typing into text boxes, check boxes/radio buttons, and drop-downs
- [FileDialogs](FileDialogs.md) — driving Open/Save As dialogs
- [WaitForDialog](WaitForDialog.md) — polling for a dialog to appear or to close

All examples assume a `DialogUtils` instance named `dialog`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var dialog = new DialogUtils();`). `keyboard` stands
for a `KeyboardUtils` instance, `windows` for a `WindowUtils` instance, and
`Logger` for your own log.
