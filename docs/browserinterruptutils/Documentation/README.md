# BrowserInterruptUtils Documentation

Worked examples for the browser interrupt handler. Every method except `IsRunning` returns `bool` with an
`out string message`, and none of them throws; the examples check `message` only where it helps.

Before you write a rule that presses something, read
[Security: what a rule can press](../README.md#security-what-a-rule-can-press).
**A click already issued may still take effect** after `Stop`, `Pause`, `SetRuleEnabled`, `SetRuleSites`, `RemoveRule` and `ClearRules` return.

> The main behavior was measured in Edge, Chrome and Firefox with local test pages; for what was not measured,
> see [Notes & Caveats](../README.md#notes--caveats).
> Run a watch-only rule first (see [Rules](Rules.md#watch-only-find-out-what-a-real-page-shows))
> to confirm what your browser actually exposes before relying on a dismiss rule.

| Page | What it covers |
|---|---|
| [Rules](Rules.md) | Describing a known browser popup: the two scopes, the matching fields (name, automation ID, role, message, process), the kinds of rule, the sites of a rule, rule order, and how to discover the names and roles a rule needs. |
| [Lifecycle](Lifecycle.md) | Start, stop, pause and resume; the settings on `Start`; when to use `Pause` around a step that drives a popup itself; the caveat that `Pause` can block on a hung browser. |
| [Results](Results.md) | Reading the counts, the open popups and the log from a later step. |
| [Events](Events.md) | The four events, their data, and the worker-thread rule. |
| [Long-wait recipes](LongWaitRecipes.md) | Dismissing a Chrome `confirm()` by clicking OK; a cookie banner by button name; a watch-only rule; diagnosing a popup that did not match. |

See the component [README](../README.md) for the exact signatures and the notes about the whole component. For ordinary
Windows dialogs use [InterruptUtils](../../interruptutils/README.md); to fill in or click
standard Win32 dialogs from a step use [DialogUtils](../../dialogutils/README.md); to
inspect a browser's UI Automation tree use [UIAutomationUtils](../../uiautomationutils/README.md).
