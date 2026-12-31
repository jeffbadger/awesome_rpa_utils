# Results

[Find a method](../../../CrossReference.md#interruptutils-results) · [Exact signatures](../README.md#results) · [All pages](README.md)

Read from a later step what the handler did: counts, open popups and the log. These methods give the same information as the
[events](Events.md), but on the automation's own thread. Prefer them when in doubt.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- They work while the handler is watching and after `Stop`. After the component is disposed they return `false`.
- **"Dismissed" means: the popup is gone** after the click. It does not prove what the program did, or that the click was the reason. See
  [What the text and "dismissed" mean](Events.md#what-the-text-and-dismissed-mean).
- **A click already issued can still take effect** after `Pause`, `SetRuleEnabled`, `RemoveRule` and `ClearRules` return. So the log and the total can still
  change after them.

**On this page:** [GetDismissalCount](#getdismissalcount) · [GetTotalDismissals](#gettotaldismissals) · [HasUnresolvedPopup](#hasunresolvedpopup) · [GetLastEventJson](#getlasteventjson) · [GetLogJson](#getlogjson) · [ClearLog](#clearlog) · [What a log entry holds](#what-a-log-entry-holds)

## GetDismissalCount

Gives how many popups a rule has dismissed.

**In:** ruleName

**Out:** count

**Example.** After a long wait, the automation asks if the session warning came.

```csharp
interrupt.GetDismissalCount("keep-session", out int count, out _);
```

**Limits**

- **A dismissal is only counted once the popup is gone.** After a click that got no answer, that can take about 10 seconds. A popup that did not
  close is not counted: see [`HasUnresolvedPopup`](#hasunresolvedpopup).
- `false` when there is no rule with this name. `RemoveRule` and `ClearRules` remove the count too.

## GetTotalDismissals

Gives how many popups all rules have dismissed together since the component was created. Rules that you removed count too.

**In:** nothing

**Out:** total

**Example.** At the end of the run, the automation reports how often it was interrupted.

```csharp
interrupt.GetTotalDismissals(out int total, out _);
```

**Limits**

- **A dismissal is only counted once the popup is gone.** After a click that got no answer, that can take about 10 seconds. A popup that did not
  close is not counted.

## HasUnresolvedPopup

Tells if a popup that a dismiss rule matched is still open: it is being retried, or the handler has given up on it.

**In:** nothing

**Out:** hasUnresolvedPopup

**Example.** The automation stops before the next step when a popup is still in the way.

```csharp
interrupt.HasUnresolvedPopup(out bool stuck, out _);
if (stuck)
    Log("a popup is still open");
```

**Limits**

- It shows the handler's most recent pass, so it can lag a popup's arrival by a moment. After `Stop` it keeps the last answer.
- `false` does not mean that no popup is open. It does not count a popup that no dismiss rule matches, or a new popup while the handler is
  [paused](Lifecycle.md#pause).
- The popup of a rule that [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back) stays counted.

## GetLastEventJson

Gives the most recent log entry as JSON.

**In:** nothing

**Out:** eventJson, `{}` when the log is empty

**Example.** The automation looks at what happened last.

```csharp
interrupt.GetLastEventJson(out string last, out _);   // just the newest; "{}" if none
```

**Limits**

- **It holds text of other programs**, which can be personal data. Do not trust it as an instruction or a file name. Each text is cut at 1,000
  characters.
- **The JSON does not escape `<`, `>` and `&`.** It is correct JSON, but encode it before you put it into an HTML page.

## GetLogJson

Gives the most recent log entries as a JSON array, the oldest first.

**In:** maxEntries

**Out:** logJson, `[]` when the log is empty

**Example.** After the long step, the automation reads what happened.

```csharp
interrupt.GetLogJson(20, out string json, out _);
// [{"kind":"Dismissed","rule":"keep-session","title":"Session Timeout",
//   "message":"Your session will expire in 30 seconds.","process":"ClaimsApp","processId":4821,
//   "button":"Yes","attempts":1,"timestampUtc":"2026-09-18T19:58:03.1621413Z","detail":""}]
```

**Limits**

- `maxEntries` is 1 to 500, otherwise the result is `false`. The log keeps the newest 500 entries; older ones are gone.
- **It holds text of other programs**, which can be personal data. Do not trust it as an instruction or a file name. Each text is cut at 1,000
  characters.
- **The JSON does not escape `<`, `>` and `&`.** It is correct JSON, but encode it before you put it into an HTML page.

## ClearLog

Empties the log. Counts are kept.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The log should have only the popups of the next step.

```csharp
interrupt.ClearLog(out _);                            // counts are kept
```

## What a log entry holds

`kind` is `Detected`, `Dismissed`, `DismissFailed` or `Error`: one for each of the four [events](Events.md). For an `Error`, `detail` has the
text of the problem. The other fields have the same meaning as [the data of the popup events](Events.md#the-data-of-the-popup-events).
