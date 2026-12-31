# Results

[Find a method](../../../CrossReference.md#browserinterruptutils-results) · [Exact signatures](../README.md#results) · [All pages](README.md)

Read from a later step what the handler did: counts, open popups and the log. These methods give the same information as the
[events](Events.md), but on the automation's own thread. Prefer them when in doubt.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- They work while the handler is watching and after `Stop`. After the component is disposed they return `false`.
- **"Dismissed" means: the popup is gone** 400 ms after the click. It does not prove what the page did, or that the click was the reason. See
  [What "dismissed" means](Events.md#what-dismissed-means).
- **A click already issued may still take effect** after `Pause`, `SetRuleEnabled` and `SetRuleSites` return. So the counts and the log can still
  change after them.

**On this page:** [GetDismissalCount](#getdismissalcount) · [GetTotalDismissals](#gettotaldismissals) · [HasUnresolvedPopup](#hasunresolvedpopup) · [GetLastEventJson](#getlasteventjson) · [GetLogJson](#getlogjson) · [ClearLog](#clearlog) · [What a log entry holds](#what-a-log-entry-holds)

## GetDismissalCount

Gives how many popups a rule has dismissed.

**In:** ruleName

**Out:** count

**Example.** After a long wait, the automation asks if the dialog came.

```csharp
browserInterrupt.GetDismissalCount("confirm-ok", out int count, out _);
```

**Limits**

- **A dismissal is only counted once the popup is gone**, 400 ms after the click. A popup that did not close is not counted: see
  [`HasUnresolvedPopup`](#hasunresolvedpopup).
- A popup that was closed less than 400 ms before `Stop` may not be counted. See
  [A dismissal is confirmed before it is counted](Lifecycle.md#a-dismissal-is-confirmed-before-it-is-counted).
- `false` when there is no rule with this name. `RemoveRule` and `ClearRules` remove the count too.

## GetTotalDismissals

Gives how many popups all rules have dismissed together since the component was created. Rules that you removed count too.

**In:** nothing

**Out:** total

**Example.** At the end of the run, the automation reports how often it was interrupted.

```csharp
browserInterrupt.GetTotalDismissals(out int total, out _);
```

**Limits**

- **A dismissal is only counted once the popup is gone**, 400 ms after the click. A popup that did not close is not counted.
- A popup that was closed less than 400 ms before `Stop`, `RemoveRule` or `ClearRules` may not be counted. See
  [A dismissal is confirmed before it is counted](Lifecycle.md#a-dismissal-is-confirmed-before-it-is-counted).

## HasUnresolvedPopup

Tells if a popup that a dismiss rule matched is still open: it is being retried, it waits for `Resume`, or the handler has given up on it.

**In:** nothing

**Out:** hasUnresolvedPopup

**Example.** The automation stops before the next step when a popup is still in the way.

```csharp
browserInterrupt.HasUnresolvedPopup(out bool stuck, out _);
if (stuck)
    Logger.Error("a popup is still open");
```

**Limits**

- It shows the handler's most recent pass, so it can lag a popup's arrival by a moment.
- **It is `false` whenever the handler is not running**: before `Start`, and from `Stop` on, even if a popup was still unresolved when it stopped. A restart
  begins with a clean slate.
- `false` does not mean that no popup is open. It does not count a popup that no dismiss rule matches, such as one on a site that is not in the
  [list of the rule](Rules.md#limit-a-rule-to-a-site).
- While the handler is [paused](Lifecycle.md#pause) it is also `true` for a popup that waits for `Resume`. So it does not say if a click was already issued.
- The popup of a rule that [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back) stays counted.

## GetLastEventJson

Gives the most recent log entry as JSON.

**In:** nothing

**Out:** eventJson, `{}` when the log is empty

**Example.** The automation looks at what happened last.

```csharp
browserInterrupt.GetLastEventJson(out string last, out _);   // just the newest; "{}" if none
```

**Limits**

- **It holds text of the page**, which can be personal data. Do not make decisions or commands from it: the page wrote it. Each text is cut at 1,000
  characters. See [Text of the page in events and in the log](Events.md#text-of-the-page-in-events-and-in-the-log).
- **The JSON does not escape `<`, `>` and `&`.** It is correct JSON, but encode it before you put it into a web page or an HTML mail.

## GetLogJson

Gives the most recent log entries as a JSON array, the oldest first.

**In:** maxEntries

**Out:** logJson, `[]` when the log is empty

**Example.** After the long step, the automation reads what happened.

```csharp
browserInterrupt.GetLogJson(20, out string json, out _);
// [{"kind":"Dismissed","rule":"confirm-ok","scope":"PageOverlay","name":"intranet.example says","role":"dialog",
//   "message":"intranet.example says","process":"chrome","processId":4821,"target":"OK",
//   "attempts":1,"timestampUtc":"2026-09-29T19:58:03.1621413Z","detail":""}]
// (illustrative: the real name, role and message come from what the browser exposes)
```

**Limits**

- `maxEntries` is 1 to 500, otherwise the result is `false`. The log keeps the newest 500 entries; older ones are gone.
- **It holds text of the page**, which can be personal data. Do not make decisions or commands from it: the page wrote it. Each text is cut at 1,000
  characters. See [Text of the page in events and in the log](Events.md#text-of-the-page-in-events-and-in-the-log).
- **The JSON does not escape `<`, `>` and `&`.** It is correct JSON, but encode it before you put it into a web page or an HTML mail.

## ClearLog

Empties the log. Counts are kept.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The log can hold personal data, and the automation does not need it any more.

```csharp
browserInterrupt.ClearLog(out _);                            // counts are kept
```

## What a log entry holds

`kind` is `Detected`, `Dismissed`, `DismissFailed` or `Error`: one for each of the four [events](Events.md). For an `Error`, `detail` has the
text of the problem. The other fields have the same meaning as [the data of the popup events](Events.md#the-data-of-the-popup-events), and `target` is
empty for a watch or a failure.
