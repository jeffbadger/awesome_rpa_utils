# InterruptUtils Documentation

Worked examples for the interrupt handler. Every method except `IsRunning` returns `bool` with an
`out string message`, and none of them throws; the examples check `message` only where it helps.

Before you write a rule that presses something, read
[Security: what a rule can press](../README.md#security-what-a-rule-can-press).
**A click already issued can still take effect** after `Pause`, `SetRuleEnabled`, `RemoveRule` and `ClearRules` return.

| Page | What it covers |
|---|---|
| [Rules](Rules.md) | Describing a known popup: matching by title, message and process; the four kinds of rule; rule order; class names; turning rules off and on. |
| [Lifecycle](Lifecycle.md) | Start, stop, pause and resume; the settings on `Start`; when to use `Pause` around a step that drives a dialog. |
| [Results](Results.md) | Reading the counts, the open popups and the log from a later step. |
| [Events](Events.md) | The four events, their data, and the worker-thread rule. |
| [Long-wait recipes](LongWaitRecipes.md) | Session-timeout during a 10-minute wait; a popup you must answer differently; diagnosing a popup that did not match. |

See the component [README](../README.md) for the exact signatures and the notes about the whole component.
