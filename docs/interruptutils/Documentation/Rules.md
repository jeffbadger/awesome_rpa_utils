# Rules

[Find a method](../../../CrossReference.md#interruptutils-rules) · [Exact signatures](../README.md#rules) · [All pages](README.md)

A rule says how to recognize one known popup and what to do about it.

> [!WARNING]
> **The other program decides what matches.** Any program in the session can show a popup with the text that your rule looks for, and the rule then presses its button. Read [Write a narrow rule](#write-a-narrow-rule) and [Security: what a rule can press](../README.md#security-what-a-rule-can-press) before you write a rule that presses something.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- You can add, remove and switch rules before or after `Start`, also while the handler is watching. A rule that you add or switch on
  while a popup is already open applies to that popup too, even with the periodic scan off.
- Rules are tried in the order in which you added them, and [the first match wins](#order-the-first-match-wins).
- The four `Add...Rule` methods need **at least one** of `titleContains`, `messageContains` and `processName`. Every one that you set must
  match. See [How a rule matches a popup](#how-a-rule-matches-a-popup).
- **A click already issued can still take effect** after `SetRuleEnabled`, `RemoveRule`, `ClearRules` and [`Pause`](Lifecycle.md#pause)
  return. No new click starts.

**On this page:** [AddDismissRuleByText](#adddismissrulebytext) · [AddDismissRuleById](#adddismissrulebyid) · [AddCloseWindowRule](#addclosewindowrule) · [AddWatchOnlyRule](#addwatchonlyrule) · [RemoveRule](#removerule) · [ClearRules](#clearrules) · [SetRuleEnabled](#setruleenabled) · [ListRulesJson](#listrulesjson) · [How a rule matches a popup](#how-a-rule-matches-a-popup) · [Write a narrow rule](#write-a-narrow-rule) · [What is checked before a click](#what-is-checked-before-a-click) · [When a click gets no answer](#when-a-click-gets-no-answer) · [Checkboxes and options](#checkboxes-and-options) · [Order: the first match wins](#order-the-first-match-wins) · [Window classes](#window-classes) · [What a rule cannot match](#what-a-rule-cannot-match)

## AddDismissRuleByText

Dismisses a matching popup by clicking the button with this text. Ignores case and the `&` access-key marker, so `Yes` finds `&Yes`.

**In:** ruleName, titleContains, messageContains, processName, buttonText [exactButtonText = true] [className = null]

- `exactButtonText: false` accepts the first button that *contains* the text.
- `className` is for a popup that is not a standard dialog: see [Window classes](#window-classes).

**Out:** nothing besides the result and `message`

**Example.** The claims application warns that the session ends. The rule clicks "Yes" to stay signed in.

```csharp
interrupt.AddDismissRuleByText(
    ruleName: "keep-session",
    titleContains: "Session Timeout",
    messageContains: "will expire",
    processName: "ClaimsApp",
    buttonText: "Yes",
    out string message);
```

**Limits**

- **It presses the button of every popup with those texts**, also of another program. [Write a narrow rule](#write-a-narrow-rule).
- **A rule is a decision.** Clicking Yes or No on a "Save changes?" popup changes what happens to your data. Write the rule for a popup
  that you have decided how to answer.
- **A click that got no answer within 2 seconds is not repeated.** It can have worked, for example by opening a second question. The popup is
  then only watched: if it closes within 10 seconds, `PopupDismissed` comes, and otherwise `PopupDismissFailed`. See
  [When a click gets no answer](#when-a-click-gets-no-answer).
- **Not every popup has buttons to click.** WinUI/UWP and custom-drawn popups have no native buttons: the rule fails, and `Detail` of
  `PopupDismissFailed` says so. See [What a rule cannot match](#what-a-rule-cannot-match).
- A popup that is disabled, usually because it waits for its own second dialog, is not touched until it is enabled again. A disabled button is not
  pressed: a popup whose button never enables ends as `PopupDismissFailed`.
- A checkbox or an option is switched only when `buttonText` is its whole text, and once for each popup. Windows cannot tell most WinForms
  checkboxes from buttons: for these, a part of the text is still enough. See [Checkboxes and options](#checkboxes-and-options).
- At least one of `titleContains`, `messageContains` and `processName` is required, and `buttonText` may not be empty.
- A rule name has at most 64 characters and must be unique (ignoring case). At most 100 rules can be defined.

## AddDismissRuleById

Dismisses a matching popup by clicking a standard button (OK, Cancel, Yes, ...) by its control ID. The language of the button text does not
matter, so it suits a machine that is not in English. Works on classic message boxes.

**In:** ruleName, titleContains, messageContains, processName, button [className = null]

`button` is an [`InterruptButton`](../README.md#interruptbutton): `Ok`, `Cancel`, `Abort`, `Retry`, `Ignore`, `Yes` or `No`.

**Out:** nothing besides the result and `message`

**Example.** The rule clicks OK on an "Update available" notice of the claims application, in any language of the button.

```csharp
interrupt.AddDismissRuleById("update-ok", "Update available", "", "ClaimsApp", InterruptButton.Ok, out _);
```

**Limits**

- **It presses the button of every popup that matches**, also of another program. [Write a narrow rule](#write-a-narrow-rule).
- **It looks only at the ID, not at the text of the button.** In a window that is not a classic message box, the control with that ID can be
  something else, also a checkbox.
- **A rule is a decision.** Clicking Yes or No on a "Save changes?" popup changes what happens to your data. Write the rule for a popup
  that you have decided how to answer.
- **A click that got no answer within 2 seconds is not repeated.** It can have worked, for example by opening a second question. The popup is
  then only watched: if it closes within 10 seconds, `PopupDismissed` comes, and otherwise `PopupDismissFailed`. See
  [When a click gets no answer](#when-a-click-gets-no-answer).
- **Not every popup has buttons to click.** WinUI/UWP and custom-drawn popups have no native buttons: the rule fails, and `Detail` of
  `PopupDismissFailed` says so. See [What a rule cannot match](#what-a-rule-cannot-match).
- A popup that is disabled, usually because it waits for its own second dialog, is not touched until it is enabled again. A disabled button is not
  pressed: a popup whose button never enables ends as `PopupDismissFailed`.
- A checkbox or an option with this ID is switched once for each popup. See [Checkboxes and options](#checkboxes-and-options).
- At least one of `titleContains`, `messageContains` and `processName` is required.
- A rule name has at most 64 characters and must be unique (ignoring case). At most 100 rules can be defined.

## AddCloseWindowRule

Dismisses a matching popup by closing its window, as its close box does. For a popup with no button to click.

**In:** ruleName, titleContains, messageContains, processName [className = null]

**Out:** nothing besides the result and `message`

**Example.** The claims application shows a notice that has no button at all. It is not a standard dialog, so the rule needs `className: "*"`.

```csharp
interrupt.AddCloseWindowRule("toast", "Notice", "", "ClaimsApp", out _, className: "*");
```

**Limits**

- **With `className: "*"` it can close any window that it matches**, also the main window of a program or a browser. Use `"*"` only when you
  need it, and [write a narrow rule](#write-a-narrow-rule).
- **Closing is a decision too.** For a message box with a Cancel button it means Cancel. For some windows it means "discard".
- **A request to close that got no answer within 2 seconds is not repeated.** It can have worked, for example by opening a second question. The
  popup is then only watched: if it closes within 10 seconds, `PopupDismissed` comes, and otherwise `PopupDismissFailed`. See
  [When a click gets no answer](#when-a-click-gets-no-answer).
- A popup that is disabled, usually because it waits for its own second dialog, is not touched until it is enabled again.
- At least one of `titleContains`, `messageContains` and `processName` is required.
- A rule name has at most 64 characters and must be unique (ignoring case). At most 100 rules can be defined.

## AddWatchOnlyRule

Only reports a matching popup, with the event [`PopupDetected`](Events.md#popupdetected) and in the log. It never touches the popup. Use it to
find out what appears before you decide how to answer it.

**In:** ruleName, titleContains, messageContains, processName [className = null]

**Out:** nothing besides the result and `message`

**Example.** The automation only wants to know if the claims application shows an unexpected error.

```csharp
interrupt.AddWatchOnlyRule("surprise", "", "unexpected error", "ClaimsApp", out _);
```

**Limits**

- **It can switch off a dismiss rule.** The first match wins, so a dismiss rule for the same popup that you added later never runs. See
  [Order: the first match wins](#order-the-first-match-wins).
- It reports nothing while the handler is [paused](Lifecycle.md#pause). A popup that is still open after `Resume` is reported then.
- At least one of `titleContains`, `messageContains` and `processName` is required.
- A rule name has at most 64 characters and must be unique (ignoring case). At most 100 rules can be defined.

## RemoveRule

Removes a rule and its dismissal count.

**In:** ruleName

**Out:** nothing besides the result and `message`

**Example.** The long step is done, so the answer to the session warning is not needed any more.

```csharp
interrupt.GetDismissalCount("keep-session", out int times, out _);   // read it first: the count goes with the rule
interrupt.RemoveRule("keep-session", out _);
```

**Limits**

- **A click already issued can still take effect after this returns.** The method waits for a dismissal that is under way, and no new one
  starts. That can take a few seconds against a slow application. But a click that got no answer within 2 seconds can still work later.
- `false` when there is no rule with this name. The case of the name does not matter.
- The count of the rule is gone. The log and [`GetTotalDismissals`](Results.md#gettotaldismissals) keep what it did.
- It forgets what the rule had decided about any popup that it had matched, so another rule can then act on a popup that is still open. The
  exception is a popup whose click got no answer: [no rule presses it again](#when-a-click-gets-no-answer).

## ClearRules

Removes every rule and every dismissal count. The log is kept.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The next part of the automation works with another application and needs other rules.

```csharp
interrupt.ClearRules(out _);
interrupt.AddDismissRuleById("printer-ok", "Printing", "is complete", "ReportTool", InterruptButton.Ok, out _);
```

**Limits**

- **A click already issued can still take effect after this returns.** The method waits for a dismissal that is under way, and no new one
  starts. That can take a few seconds against a slow application. But a click that got no answer within 2 seconds can still work later.
- The counts of all rules are gone. The log and [`GetTotalDismissals`](Results.md#gettotaldismissals) keep what they did.
- It forgets what the rules had decided about any popup that they had matched, so a new rule can act on a popup that is still open. The
  exception is a popup whose click got no answer: [no rule presses it again](#when-a-click-gets-no-answer).
- It does not stop the watch. Use [`Stop`](Lifecycle.md#stop) for that.

## SetRuleEnabled

Turns a rule off or on without removing it.

**In:** ruleName, enabled

**Out:** nothing besides the result and `message`

**Example.** One step answers the session warning itself, so the rule is off during that step.

```csharp
interrupt.SetRuleEnabled("keep-session", false, out _);   // leave these popups alone for now
// ...
interrupt.SetRuleEnabled("keep-session", true, out _);
```

**Limits**

- **A click already issued can still take effect after you turn a rule off.** The method waits for a dismissal that is under way, and no new
  one starts. That can take a few seconds against a slow application. But a click that got no answer within 2 seconds can still work later.
- Turning a rule on also clears the stop of a rule that [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back) because it dismissed too
  many popups. Find out first why the popup keeps coming back.
- Turning a rule on makes it look again at popups that are already open, and it retries popups that it had given up on. It does not retry a popup
  [whose click got no answer](#when-a-click-gets-no-answer).
- `false` when there is no rule with this name. The case of the name does not matter.

## ListRulesJson

Lists the rules as JSON, with their state, whether each has stopped itself, and its dismissal count.

**In:** nothing

**Out:** rulesJson, `[]` when there are no rules

**Example.** The automation writes its rules to its own log.

```csharp
interrupt.ListRulesJson(out string json, out _);
// [{"name":"keep-session","action":"ClickButtonText","titleContains":"Session Timeout",
//   "messageContains":"will expire","processName":"ClaimsApp","className":"#32770",
//   "button":"Yes","enabled":true,"stopped":false,"dismissals":3}]
```

`"stopped": true` means that the rule [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back).

## How a rule matches a popup

Three things identify a popup, and **every one you set must match**:

- `titleContains` - its title bar text.
- `messageContains` - its message: the first non-empty text control inside it.
- `processName` - the application that owns it, with or without `.exe`.

All three compare ignoring case, and the first two by substring. Leave a criterion
empty (`""`) to not check it. **At least one is required**: a rule with none would
match every dialog on the desktop, so it is refused.

### How `messageContains` reads the message

- **The text is matched literally.** There are no wildcards and no regular expressions:
  `*`, `.` and the like are ordinary characters. Use a distinctive phrase from the message.
- **Only one text control is read: the first non-empty one.** That is the first static text
  control the popup lists among its child controls, which for a classic message box is the
  message above the buttons. Text in any later control is never seen, so if a popup has a
  heading and a separate body line, `messageContains` can match the heading only. If the text
  you need is in a later control, match on a phrase from the heading, or on the title or process.
- **The message is read last when choosing a rule, and reused within one pass.** The class,
  title and process are checked first; while looking for a matching rule the message is read
  only for a rule that has `messageContains` and has already matched on those, and the text is
  reused by any later rule in the same pass. Reading it means a call into the popup's
  application, so set `titleContains` or `processName` too and the message is not read for
  popups those already rule out.
- **It is also read for the record, and again on later looks.** Once a rule has been chosen
  (and has not stopped itself for dismissing too many popups) the message is read, if it has not
  been already, so the events and the log can carry it,
  even for a rule with no `messageContains`. And a popup is looked at more than once (again
  shortly after it appears, and by each periodic scan while it stays open and unresolved), and
  every look reads it afresh, so one popup's message can be read several times.

## Write a narrow rule

The program that shows a popup decides its texts, so a rule presses the button of **every** popup with those texts.

- Set `processName`. A "Session Timeout" popup from some other application is then left alone. The name is only the file name of the
  program, so it does not prove which program it is.
- Use a whole phrase that only this popup has, not one common word.
- Keep `exactButtonText` at `true`.
- Use `className: "*"` only when you need it. A close rule with it can close any window that it matches, also a main window.
- Have the rule on only while you need it (`SetRuleEnabled`).

## What is checked before a click

Directly before a click or a close, the popup and the button are read again:

- The window class, the title, the process and (for a rule with `messageContains`) the message must still match the rule.
- The button must still be in the popup, be enabled, and have the text or the ID of the rule.
- The rule must still be on, and the handler not paused.

It compares with the rule and not with the earlier text, so a button such as `Stay (9)` that counts down still works with
`exactButtonText: false`. If something does not match or cannot be read, nothing is pressed. The popup is tried again within `maxAttempts`,
and then `PopupDismissFailed` gives the reason. A program can still change after this read: the gap is small, not closed.

A popup that is **disabled** waits for something else, usually its own second dialog. It is not touched, and that is no attempt. The handler looks
again every 250 ms and acts when the popup is enabled. After 10 seconds one `InterruptError` says so.

## When a click gets no answer

A click can get no answer within 2 seconds although it arrived, for example because it opened a second question. **That popup is not pressed
again**, also not when you switch the rule off and on, or when another rule matches it. It is watched for 10 seconds:

- It closes in that time: one `PopupDismissed`.
- It is still open: one `PopupDismissFailed`.

This also holds for a program that shows a new question in the same window. Only `Stop` and `Start` make the handler forget it.

**Such a click can still take effect later**, also after `Pause`, `SetRuleEnabled`, `RemoveRule` or `ClearRules` has returned: the
handler cannot take it back.

If Windows says that the click did not arrive, it is tried again. The usual reason is a program that runs as administrator
while the automation does not; `Detail` then says so.

## Checkboxes and options

Pressing a checkbox changes a setting, and can be a consent. A rule switches a checkbox or an option only if `buttonText` is its **whole** text
(also with `exactButtonText: false`) or by its ID, and only once for each popup. With `Accept`, a checkbox "Accept marketing mail" is passed over, and the
next button that matches is used. A frame around other controls (a group box) is never pressed.

**Not covered:** most WinForms checkboxes and options draw themselves, and Windows does not tell them from buttons. A rule with
`exactButtonText: false` can still switch one, and a retry can switch it back. Keep `exactButtonText` at `true` for WinForms windows.

## Order: the first match wins

Rules are tried in the order you added them. A watch-only rule placed *before* a
dismiss rule for the same popup will report it and stop there, so the dismiss rule
never runs. Put specific rules before general ones.

## Window classes

By default a rule matches a standard dialog (window class `#32770`), which is what a
message box and most common dialogs are. Pass `className` to match something else:

- `className: "*"` - any window class. Needed for a popup that is an ordinary
  application window, such as a WinForms or WPF form used as a notification.
- a specific class name - just that class. Read it with `WindowUtils.GetWindowClassName`, or a tool such as Spy++.

A `*` rule still needs a title, message or process, so it cannot match everything.

## What a rule cannot match

- **Popups with no native buttons** (WinUI/UWP dialogs, custom-drawn popups): a click
  rule fails with a message saying so. Use a close rule, or drive it with
  [KeyboardUtils](../../keyboardutils/README.md) or [UIAutomationUtils](../../uiautomationutils/README.md).
- **A message the popup draws itself** cannot be matched with `messageContains`,
  because there is no text control to read. Match on title or process instead.
- **Popups of the automation's own process** are never touched.
