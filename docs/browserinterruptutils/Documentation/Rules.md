# Rules

[Find a method](../../../CrossReference.md#browserinterruptutils-rules) · [Exact signatures](../README.md#rules) · [All pages](README.md)

A rule says how to recognize one known browser popup and what to do about it.

> [!WARNING]
> **The page decides what matches.** Any page, advertisement or iframe can show a popup with the text that your rule looks for, and the rule then presses its button. Without a list of sites, a rule works on each site. Read [Write a narrow rule](#write-a-narrow-rule) and [Security: what a rule can press](../README.md#security-what-a-rule-can-press) before you write a rule that presses something.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- You can add, remove and switch rules before or after `Start`, also while the handler is watching. A rule that you add or switch on
  while a popup is already open applies to that popup too.
- Rules are tried in the order in which you added them, and [the first match wins](#order-the-first-match-wins).
- **There are two kinds of popup**, a window of its own and an element in the page, and each has its own `Add...` methods. See [Two scopes](#two-scopes).
- The seven `Add...Rule` methods need `processName` **and** at least one more criterion. Every one that you set must match. See
  [How a rule matches a popup](#how-a-rule-matches-a-popup).
- A rule name has at most 64 characters and must be unique (ignoring case). You can define up to 100 rules.
- **A click already issued may still take effect** after `SetRuleEnabled`, `SetRuleSites`, `RemoveRule`, `ClearRules` and
  [`Pause`](Lifecycle.md#pause) return. No new click starts.

**On this page:** [AddNativeDialogDismissRuleByName](#addnativedialogdismissrulebyname) · [AddNativeDialogDismissRuleByAutomationId](#addnativedialogdismissrulebyautomationid) · [AddNativeDialogCloseRule](#addnativedialogcloserule) · [AddNativeDialogWatchOnlyRule](#addnativedialogwatchonlyrule) · [AddPageOverlayDismissRuleByName](#addpageoverlaydismissrulebyname) · [AddPageOverlayDismissRuleByAutomationId](#addpageoverlaydismissrulebyautomationid) · [AddPageOverlayWatchOnlyRule](#addpageoverlaywatchonlyrule) · [RemoveRule](#removerule) · [ClearRules](#clearrules) · [SetRuleEnabled](#setruleenabled) · [SetRuleSites](#setrulesites) · [ListRulesJson](#listrulesjson) · [Two scopes](#two-scopes) · [Write a narrow rule](#write-a-narrow-rule) · [Limit a rule to a site](#limit-a-rule-to-a-site) · [How a rule matches a popup](#how-a-rule-matches-a-popup) · [How an element is pressed](#how-an-element-is-pressed) · [Worked recipes](#worked-recipes) · [Finding the names and roles to use](#finding-the-names-and-roles-to-use) · [Order: the first match wins](#order-the-first-match-wins) · [What a rule cannot match](#what-a-rule-cannot-match)

## AddNativeDialogDismissRuleByName

Dismisses a matching native dialog by pressing the element with this name inside it, usually a button. A native dialog is a popup that is a
window of its own, such as the *Leave site?* question of Edge and Chrome.

**In:** ruleName, nameContains, messageContains, processName, targetElementName [exactTargetElementName = true] [roleContains = null]

- `exactTargetElementName: false` accepts an element whose name *contains* the text.
- `roleContains` looks at the role of the popup, such as `dialog`.

**Out:** nothing besides the result and `message`

**Example.** The automation leaves a page with a form, and has decided to give up what was typed. The rule presses "Leave".

```csharp
browserInterrupt.AddNativeDialogDismissRuleByName(
    ruleName: "leave-site",
    nameContains: "Leave site?",
    messageContains: "",
    processName: "chrome",
    targetElementName: "Leave",
    out string message);
```

**Limits**

- **It never sees an `alert`, `confirm` or `prompt`** of Edge, Chrome and Firefox (measured): these are not windows of their own. Use
  [`AddPageOverlayDismissRuleByName`](#addpageoverlaydismissrulebyname) with `roleContains: "dialog"`.
- **It presses the button of every dialog that matches**, of each site, until [`SetRuleSites`](#setrulesites) limits it. [Write a narrow rule](#write-a-narrow-rule).
- **A rule is a decision.** "Leave" gives up unsaved data. Write a rule only for a popup that you have decided how to answer.
- **It never acts on a window that looks like a main window**, such as a browser window whose tab title has the text of the rule. Nothing in it is
  searched or pressed, and one `PopupDismissFailed` says so. See
  [Native rules refuse main-window-like windows](#native-rules-refuse-main-window-like-windows).
- **It refuses [the browser's own prompts](#the-browsers-own-prompts-are-refused) only when it recognizes them.** A wide rule or a newer browser can make
  it miss one, and the rule then presses its button, for example of a permission. Do not write a rule that matches such a prompt.
- It also refuses a window that holds a web page, such as picture-in-picture, but not when the pages of the window cannot be read.
- A checkbox or a switch is changed only when `targetElementName` is its whole name and `exactTargetElementName` is `true`, and once for each popup.
  See [Checkboxes and switches](#checkboxes-and-switches).
- *Leave site?* in Firefox was only seen, never dismissed in a test.
- `processName` is required, and at least one of `nameContains`, `messageContains` and `roleContains`. `targetElementName` may not be empty.
- Names and roles follow the display language of the browser and of Windows.

## AddNativeDialogDismissRuleByAutomationId

Dismisses a matching native dialog by pressing the element with this automation ID inside it. The language of the button does not matter.

**In:** ruleName, nameContains, messageContains, processName, targetAutomationId [roleContains = null]

`targetAutomationId` is the whole ID. Upper and lower case do not matter.

**Out:** nothing besides the result and `message`

**Example.** A tool such as Accessibility Insights showed that the button of a browser dialog has the ID `leave-button` (an invented ID: look up the
real one).

```csharp
browserInterrupt.AddNativeDialogDismissRuleByAutomationId(
    "leave-site-by-id", nameContains: "Leave site?", messageContains: "", processName: "msedge",
    targetAutomationId: "leave-button", out _);
```

**Limits**

- **It never sees an `alert`, `confirm` or `prompt`** of Edge, Chrome and Firefox (measured): these are not windows of their own. Use
  [`AddPageOverlayDismissRuleByAutomationId`](#addpageoverlaydismissrulebyautomationid) or
  [`AddPageOverlayDismissRuleByName`](#addpageoverlaydismissrulebyname).
- **It presses the button of every dialog that matches**, of each site, until [`SetRuleSites`](#setrulesites) limits it. [Write a narrow rule](#write-a-narrow-rule).
- **A rule is a decision.** "Leave" gives up unsaved data. Write a rule only for a popup that you have decided how to answer.
- **It never acts on a window that looks like a main window**, such as a browser window whose tab title has the text of the rule. Nothing in it is
  searched or pressed, and one `PopupDismissFailed` says so. See
  [Native rules refuse main-window-like windows](#native-rules-refuse-main-window-like-windows).
- **It refuses [the browser's own prompts](#the-browsers-own-prompts-are-refused) only when it recognizes them.** A wide rule or a newer browser can make
  it miss one, and the rule then presses its button, for example of a permission. Do not write a rule that matches such a prompt.
- It also refuses a window that holds a web page, such as picture-in-picture, but not when the pages of the window cannot be read.
- **Automation IDs are best-effort.** They are more dependable for the buttons of a native dialog than for elements of a page. See
  [Caveats specific to UI Automation and browsers](#caveats-specific-to-ui-automation-and-browsers).
- A checkbox or a switch with this ID is changed once for each popup. See [Checkboxes and switches](#checkboxes-and-switches).
- *Leave site?* in Firefox was only seen, never dismissed in a test.
- `processName` is required, and at least one of `nameContains`, `messageContains` and `roleContains`. `targetAutomationId` may not be empty.

## AddNativeDialogCloseRule

Dismisses a matching native dialog by closing its window, for a dialog with nothing worth pressing.

**In:** ruleName, nameContains, messageContains, processName [roleContains = null]

**Out:** nothing besides the result and `message`

**Example.** The rule closes the *Leave site?* question of Chrome, and does not choose one of its buttons.

```csharp
browserInterrupt.AddNativeDialogCloseRule(
    "close-leave-site", nameContains: "Leave site?", messageContains: "", processName: "chrome", out _, roleContains: "dialog");
```

**Limits**

- **It never sees an `alert`, `confirm` or `prompt`** of Edge, Chrome and Firefox (measured): these are not windows of their own. There is no close
  rule for a page overlay, because it has no window to close: use [`AddPageOverlayDismissRuleByName`](#addpageoverlaydismissrulebyname).
- **It closes every dialog that matches**, of each site, until [`SetRuleSites`](#setrulesites) limits it. [Write a narrow rule](#write-a-narrow-rule).
- **Closing is a decision too.** What it means depends on the dialog: try it on a test page first.
- **It never closes a window that looks like a main window**, such as a browser window whose tab title has the text of the rule: that would close the
  whole browser. One `PopupDismissFailed` says so. See
  [Native rules refuse main-window-like windows](#native-rules-refuse-main-window-like-windows).
- **It refuses [the browser's own prompts](#the-browsers-own-prompts-are-refused) only when it recognizes them.** It can miss one of a newer browser, and
  then closes it. Do not write a rule that matches such a prompt. A window with so many elements (`maxOverlayNodes` of [`Start`](Lifecycle.md#start))
  that it cannot tell if it is such a prompt is refused too.
- It also refuses a window that holds a web page, such as picture-in-picture, but not when the pages of the window cannot be read.
- *Leave site?* in Firefox was only seen, never dismissed in a test.
- `processName` is required, and `nameContains` or `messageContains`. `roleContains` alone is not enough for this rule.

## AddNativeDialogWatchOnlyRule

Only reports a matching native dialog, with the event [`PopupDetected`](Events.md#popupdetected) and in the log. It never touches the dialog. Use
it to find out what appears before you decide how to answer it.

**In:** ruleName, nameContains, messageContains, processName [roleContains = null]

**Out:** nothing besides the result and `message`

**Example.** The automation wants to know which dialog windows Chrome shows.

```csharp
browserInterrupt.AddNativeDialogWatchOnlyRule("any-chrome-dialog", "", "", "chrome", out _, roleContains: "dialog");
```

**Limits**

- **It never sees an `alert`, `confirm` or `prompt`** of Edge, Chrome and Firefox (measured): these are not windows of their own. Use
  [`AddPageOverlayWatchOnlyRule`](#addpageoverlaywatchonlyrule).
- **It can switch off a dismiss rule.** The first match wins, so a native dismiss rule for the same popup that you added later never runs. See
  [Order: the first match wins](#order-the-first-match-wins).
- It also reports what the other native rules refuse: a window that looks like a main window, the browser's own prompts, and a window that holds a
  web page. So it can be noisy.
- It also reports while the handler is [paused](Lifecycle.md#pause), because that does not touch the popup.
- `processName` is required, and at least one of `nameContains`, `messageContains` and `roleContains`.

## AddPageOverlayDismissRuleByName

Dismisses a matching popup inside the page by pressing the element with this name inside it, such as `Accept all`. This is the rule for a JavaScript
`alert`, `confirm` or `prompt`, a cookie banner, and a dialog that the page draws itself.

**In:** ruleName, nameContains, messageContains, processName, targetElementName [exactTargetElementName = true] [roleContains = null] [automationIdContains = null]

- `exactTargetElementName: false` accepts an element whose name *contains* the text.
- `roleContains` looks at the role of the popup, such as `dialog`. `automationIdContains` looks at its automation ID.

**Out:** nothing besides the result and `message`

**Example.** The page shows its own dialog, `<div role="dialog" aria-label="Session about to expire">`. The rule presses "Stay signed in".

```csharp
browserInterrupt.AddPageOverlayDismissRuleByName(
    ruleName: "stay-signed-in",
    nameContains: "Session about to expire",
    messageContains: "",
    processName: "chrome",
    targetElementName: "Stay signed in",
    out string message,
    roleContains: "dialog");
```

**Limits**

- **It presses the button of every popup that matches**, in every tab and window of that browser and of each site, until
  [`SetRuleSites`](#setrulesites) limits it. [Write a narrow rule](#write-a-narrow-rule).
- **A rule is a decision.** Clicking OK or Cancel on a `confirm()` changes what the page does next. Write a rule only for a popup that you have decided
  how to answer.
- **It cannot tell two `confirm` questions of one site apart**: it answers both. `messageContains` does not see the question of an `alert`, `confirm` or `prompt`.
  See [How `messageContains` reads the message](#how-messagecontains-reads-the-message).
- **A popup inside an iframe is found and pressed**, also when the iframe is of another site, unless the rule has a list of sites without that site.
- **With only `nameContains` it can match the popup's own button** and not the dialog around it. Add `roleContains`, for example `dialog`.
- `processName` is compared with the browser window that the overlay was found in. See
  [A page overlay belongs to its window's process](#a-page-overlay-belongs-to-its-windows-process).
- On a very large page the popup can be found late, or not at all. See [How page overlays are found](Lifecycle.md#how-page-overlays-are-found).
- `automationIdContains` is best-effort: Chromium does not guarantee that the `id` of a page element reaches UI Automation. Match by name and role first.
- **It refuses [the browser's own prompts](#the-browsers-own-prompts-are-refused) only when it recognizes them.** A wide rule or a newer browser can make
  it miss one, and the rule then presses its button, for example of a permission. Do not write a rule that matches such a prompt.
- A checkbox or a switch is changed only when `targetElementName` is its whole name and `exactTargetElementName` is `true`, and once for each popup.
  See [Checkboxes and switches](#checkboxes-and-switches).
- `processName` is required, and at least one of `roleContains`, `nameContains` and `automationIdContains`. `messageContains` alone is not enough.
  `targetElementName` may not be empty.
- Names and roles follow the display language of the browser and of Windows.

## AddPageOverlayDismissRuleByAutomationId

Dismisses a matching popup inside the page by pressing the element with this automation ID inside it.

**In:** ruleName, nameContains, messageContains, processName, targetAutomationId [roleContains = null] [automationIdContains = null]

`targetAutomationId` is the whole ID of the button. `automationIdContains` is a part of the ID of the popup. Upper and lower case do not matter.

**Out:** nothing besides the result and `message`

**Example.** The button of a cookie banner has the stable ID `reject-all`, and the log or an inspection tool showed that it reaches UI Automation.

```csharp
browserInterrupt.AddPageOverlayDismissRuleByAutomationId(
    "cookie-banner-by-id", nameContains: "cookies", messageContains: "", processName: "msedge",
    targetAutomationId: "reject-all", out _, roleContains: "dialog");
```

**Limits**

- **Automation IDs are best-effort for page content.** Chromium does not guarantee that the `id` or `data-*` attributes of a page reach UI Automation,
  so match page elements by name and role first. This is also true for `automationIdContains`. See
  [Caveats specific to UI Automation and browsers](#caveats-specific-to-ui-automation-and-browsers).
- **It presses the button of every popup that matches**, in every tab and window of that browser and of each site, until
  [`SetRuleSites`](#setrulesites) limits it. [Write a narrow rule](#write-a-narrow-rule).
- **A rule is a decision.** What you press changes what the page does next. Write a rule only for a popup that you have decided how to answer.
- **A popup inside an iframe is found and pressed**, also when the iframe is of another site, unless the rule has a list of sites without that site.
- **With only `nameContains` it can match the popup's own button** and not the dialog around it. Add `roleContains`, for example `dialog`.
- `messageContains` does not see the question of an `alert`, `confirm` or `prompt`. See
  [How `messageContains` reads the message](#how-messagecontains-reads-the-message).
- `processName` is compared with the browser window that the overlay was found in. See
  [A page overlay belongs to its window's process](#a-page-overlay-belongs-to-its-windows-process).
- On a very large page the popup can be found late, or not at all. See [How page overlays are found](Lifecycle.md#how-page-overlays-are-found).
- **It refuses [the browser's own prompts](#the-browsers-own-prompts-are-refused) only when it recognizes them.** A wide rule or a newer browser can make
  it miss one, and the rule then presses its button, for example of a permission. Do not write a rule that matches such a prompt.
- A checkbox or a switch with this ID is changed once for each popup. See [Checkboxes and switches](#checkboxes-and-switches).
- `processName` is required, and at least one of `roleContains`, `nameContains` and `automationIdContains`. `messageContains` alone is not enough.
  `targetAutomationId` may not be empty.

## AddPageOverlayWatchOnlyRule

Only reports a matching popup inside the page, with the event [`PopupDetected`](Events.md#popupdetected) and in the log. It never touches the popup.
Use it to find out what a page shows before you decide how to answer it.

**In:** ruleName, nameContains, messageContains, processName [roleContains = null] [automationIdContains = null]

**Out:** nothing besides the result and `message`

**Example.** The automation wants to know which dialogs the pages in Chrome show.

```csharp
browserInterrupt.AddPageOverlayWatchOnlyRule("any-chrome-dialog-role", "", "", "chrome", out _, roleContains: "dialog");
```

**Limits**

- **It can switch off a dismiss rule.** The first match wins, so a page overlay dismiss rule for the same popup that you added later never runs. See
  [Order: the first match wins](#order-the-first-match-wins).
- It works in every tab and window of that browser and of each site, also in an iframe of another site, until [`SetRuleSites`](#setrulesites) limits it.
- It also reports while the handler is [paused](Lifecycle.md#pause), because that does not touch the popup.
- `processName` is compared with the browser window that the overlay was found in. See
  [A page overlay belongs to its window's process](#a-page-overlay-belongs-to-its-windows-process).
- On a very large page the popup can be found late, or not at all. See [How page overlays are found](Lifecycle.md#how-page-overlays-are-found).
- `automationIdContains` is best-effort: Chromium does not guarantee that the `id` of a page element reaches UI Automation.
- `processName` is required, and at least one of `roleContains`, `nameContains` and `automationIdContains`. `messageContains` alone is not enough.

## RemoveRule

Removes a rule and its dismissal count.

**In:** ruleName

**Out:** nothing besides the result and `message`

**Example.** The long step is done, so the answer to the session warning is not needed any more.

```csharp
browserInterrupt.GetDismissalCount("stay-signed-in", out int times, out _);   // read it first: the count goes with the rule
browserInterrupt.RemoveRule("stay-signed-in", out _);
```

**Limits**

- **A click already issued may still take effect after this returns.** No new click starts. See
  [An already-issued dismissal may still take effect](Lifecycle.md#an-already-issued-dismissal-may-still-take-effect).
- **It can block on a hung browser.** It waits for a click that is under way, and that call has no timeout. See
  [Pause can block on a hung browser](Lifecycle.md#pause-can-block-on-a-hung-browser).
- A popup that this rule pressed less than 400 ms ago is neither counted nor reported, also when it closes.
- `false` when there is no rule with this name. The case of the name does not matter.
- The count of the rule is gone. The log and [`GetTotalDismissals`](Results.md#gettotaldismissals) keep what it did.
- It forgets what the rule had decided about a popup, so another rule can then act on a popup that is still open.

## ClearRules

Removes every rule and every dismissal count. The log is kept.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The next part of the automation works with another site and needs other rules.

```csharp
browserInterrupt.ClearRules(out _);
browserInterrupt.AddPageOverlayDismissRuleByName(
    "ack-refresh", "Refresh needed", "", "chrome", "OK", out _, roleContains: "dialog");
```

**Limits**

- **A click already issued may still take effect after this returns.** No new click starts for the removed rules. See
  [An already-issued dismissal may still take effect](Lifecycle.md#an-already-issued-dismissal-may-still-take-effect).
- **It can block on a hung browser.** It waits for a click that is under way, and that call has no timeout. See
  [Pause can block on a hung browser](Lifecycle.md#pause-can-block-on-a-hung-browser).
- A popup that a rule pressed less than 400 ms ago is neither counted nor reported, also when it closes.
- The counts of all rules are gone. The log and [`GetTotalDismissals`](Results.md#gettotaldismissals) keep what they did.
- It does not stop the watch. Use [`Stop`](Lifecycle.md#stop) for that.

## SetRuleEnabled

Turns a rule off or on without removing it.

**In:** ruleName, enabled

**Out:** nothing besides the result and `message`

**Example.** One step answers the cookie banner itself, so the rule is off during that step.

```csharp
browserInterrupt.SetRuleEnabled("cookie-banner", false, out _);   // leave this banner alone for now
// ...
browserInterrupt.SetRuleEnabled("cookie-banner", true, out _);
```

**Limits**

- **A click already issued may still take effect after you turn a rule off**, and its event may still come. No new click starts. See
  [An already-issued dismissal may still take effect](Lifecycle.md#an-already-issued-dismissal-may-still-take-effect).
- **Turning a rule off can block on a hung browser.** It waits for a click that is under way, and that call has no timeout. Turning a rule on never waits.
  See [Pause can block on a hung browser](Lifecycle.md#pause-can-block-on-a-hung-browser).
- Turning a rule on also clears the stop of a rule that [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back) because it dismissed too
  many popups. Find out first why the popup keeps coming back.
- Turning a rule on makes it look again at popups that are already open, and it retries popups that it had given up on.
- `false` when there is no rule with this name. The case of the name does not matter.

## SetRuleSites

Limits a rule to named sites. A popup of another site, or of an iframe of another site, is then left alone. An empty text removes the limit.

**In:** ruleName, sites

`sites` has commas between the entries, such as `shop.example, *.shop.example`. What an entry can be, and which address counts:
[Limit a rule to a site](#limit-a-rule-to-a-site).

**Out:** nothing besides the result and `message`

**Example.** The rule for the cookie banner works only on the shop.

```csharp
if (!browserInterrupt.SetRuleSites("cookie-banner", "shop.example, *.shop.example", out string message))
    throw new InvalidOperationException(message);   // the list was not set: do not start
```

**Limits**

- **Call it before `Start`, or while paused.** Between `Add...Rule` and `SetRuleSites`, a running watch has a rule without a limit.
- **Look at the result.** With an invalid list it returns `false` and changes nothing, so the rule keeps its old list, or no limit. An empty text removes the limit:
  check a list that comes from a file or a variable.
- **Without `http://` an entry is only for `https` pages.** The list has at most 20 entries.
- **A popup in an iframe needs both sites in the list**: that of the iframe and that of the page around it.
- **When the address cannot be read, nothing is pressed.** The log and [`InterruptError`](Events.md#interrupterror) say so once for the rule.
- **A click already issued may still take effect after this returns**, also on a site that is not in the new list. No new click starts under the old list. See
  [An already-issued dismissal may still take effect](Lifecycle.md#an-already-issued-dismissal-may-still-take-effect).
- **It can block on a hung browser.** It waits for a click that is under way, and that call has no timeout. See
  [Pause can block on a hung browser](Lifecycle.md#pause-can-block-on-a-hung-browser).
- Not tested: browsers other than Edge, Chrome and Firefox, older versions, and `Leave site?` in Firefox.
- `false` when there is no rule with this name. The case of the name does not matter.

## ListRulesJson

Lists the rules as JSON, with their state, whether each has stopped itself, its dismissal count and its sites.

**In:** nothing

**Out:** rulesJson, `[]` when there are no rules

**Example.** The automation writes its rules to its own log.

```csharp
browserInterrupt.ListRulesJson(out string json, out _);
// [{"name":"confirm-ok","scope":"PageOverlay","action":"InvokeByName","nameContains":"intranet.example says",
//   "messageContains":"","processName":"chrome","roleContains":"dialog",
//   "automationIdContains":"","target":"OK","exactTargetName":true,
//   "enabled":true,"stopped":false,"dismissals":2,"sites":"intranet.example"}]
```

`"stopped": true` means that the rule [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back).

## Two scopes

The method you call picks the scope. The two kinds of popup are found in different ways and
dismissed in different ways, so the API keeps them apart rather than taking a flag.

| Scope | Popup | How it is found | How it is dismissed |
|---|---|---|---|
| `NativeDialog` | A popup that is a window of its own: in Edge and Chrome the `beforeunload` question ("Leave site?"), but **not** `alert`, `confirm` and `prompt` (see [below](#caveats-specific-to-ui-automation-and-browsers)). | It is a window of its own, so a new window in the browser's process is noticed through UI Automation window events and a periodic window sweep (`sweepIntervalMs`). | Invoke a button inside it by name or automation ID, or close its window. |
| `PageOverlay` | An element inside the page: an ARIA `role="dialog"`/`"alertdialog"` overlay, a cookie banner. Also a JavaScript `alert`, `confirm` or `prompt`. | It has no window, so the component walks the browser window's UI Automation tree (bounded by `maxOverlayNodes` and `maxOverlayDepth`), woken by page-structure changes and by a periodic sweep (`overlaySweepIntervalMs`). | Invoke a control inside it by name or automation ID. There is no close rule: an overlay has no window to close. |

A page overlay costs more to find than a native dialog, so overlay discovery runs only for
browser processes that an overlay rule names. Every rule must name its process (see below), so the
component never looks at, or acts on, an application no rule names.

## Write a narrow rule

A rule presses a button without asking, in a browser that may be signed in. **The page decides what matches**: the name, role,
message and automation ID all come from the page. **Without a list of sites a rule works on each site**, in every tab and window of
the browser, also for an advertisement or an iframe in a page that you trust. So:

1. **Set more than one criterion**: `roleContains`, and a `nameContains` or `messageContains` with a whole phrase that only this popup has.
   A rule for "any dialog with an OK button" answers every question of every site.
2. **Leave `exactTargetElementName` at `true`.** With `false`, `OK` also matches `Book now`, and `Accept` matches `Accept and pay`.
3. **Choose the harmless button**: `Close`, `Cancel`, `Reject all`. A wrong match then does the least damage.
4. **Limit the rule to your sites** with `SetRuleSites`: see [below](#limit-a-rule-to-a-site).
5. **Have the rule active only when you need it**: `SetRuleEnabled`, or `Pause` around other work. Keep only the sites open that the
   automation needs.
6. **Try it first as a watch-only rule** and read the log: it shows everything that the criteria match.

### What the component checks before a click

Directly before it presses, it reads the popup and the button from the browser again. It presses only if:

- the popup still matches the rule (name, role, automation ID, process and message),
- the button still has the name or automation ID of the rule, is enabled, and is still inside that popup,
- the popup is not one of the browser's own prompts (see below),
- the pages around the button are still in the rule's list of sites, if it has one,
- the rule is still on, and the component is not paused or stopped.

It compares with the rule, not with the old text, so a button that counts down (`Accept (5)`) still works with
`exactTargetElementName: false`. A popup that changed is looked at again, within `maxAttempts`.

**What remains:** a page can still change something after that read, and it can keep the name of a button and change what the button does.

### Limit a rule to a site

```csharp
browserInterrupt.AddPageOverlayDismissRuleByName(
    "cookie-banner", nameContains: "cookies", messageContains: "", processName: "msedge",
    targetElementName: "Reject all", out _, roleContains: "dialog");
if (!browserInterrupt.SetRuleSites("cookie-banner", "shop.example, *.shop.example", out string message))
    throw new InvalidOperationException(message);   // the list was not set: do not start
browserInterrupt.Start(out message);
```

**Call it before `Start`, or while paused.** Between `Add...Rule` and `SetRuleSites` a running watch has a rule without a limit. Look at the
result: with an invalid list the method returns `false` and changes nothing. An empty text removes the limit, so check a
list that comes from a file or a variable.

| Entry | Matches |
|---|---|
| `shop.example` | This host only, on `https`, on any port |
| `*.shop.example` | Each subdomain on `https`, but not `shop.example` itself |
| `shop.example:8443` | This host on this port only, on `https` |
| `http://intranet.example` | This host on `http` only. Without `http://` an entry never matches an unencrypted page |

Put commas between entries, at most 20. A path, a user name, `*` alone and `*.com` are refused. The whole host is compared: `shop.example.evil.test` is
not `shop.example`. Take care with a `*.` before a domain where anybody can get a name, such as `*.co.uk` or the domain of a hosting service.

**Which address counts.** The component asks the browser for the address of the page itself. It does not read the address bar, so it also
works with `--app` and `--kiosk`.

- **A popup in a page:** the page must be in the list, and each page around it. A popup in an iframe needs the site of the iframe **and** the
  site of the page. An advertisement in your page is left alone, and so is your page in an iframe of another site.
  An iframe without an address of its own (`about:blank`, `srcdoc`) counts as the page around it.
- **A JavaScript dialog, or another window of the browser:** the page in front in that browser window must be in the list. If the name of the dialog has an
  address (`shop.example says`), that must be in the list too.
- **A dialog without an address in its name** (`Leave site?`) is judged by the page in front only. So the *Leave site?* question that an iframe of another site
  causes is answered when the page around it is in the list. The same goes for a name with a host without a dot, such as `intranet says`,
  because it does not look like an address.
- **The address cannot be read**, or the page is no web page (`data:`, `file:`, a page of the browser): nothing is pressed. The log and `InterruptError` say this
  once for the rule, and again only after an address was read. A page of the browser that is visible next to your page, such as a side panel,
  can have this effect on dialogs. If the log says this for a page that is in your list, leave the browser open on another page for some seconds, and
  then open the site.

Measured in Edge 159, Chrome 159, Chrome for Testing 159 and Firefox 162. Not tested: other browsers, such as Brave, Opera and Vivaldi, older versions, and
`Leave site?` in Firefox. A browser that gives no address leaves the rule without any effect: it does not press on an unlisted site.

A popup on another site is not an error: the rule does not match, and the next rule is tried. There is one exception:
when the popup is on a listed site, but the button is in an iframe of another site inside that popup, the popup is left alone and no other rule gets it. A watch-only rule follows its list too.

### The browser's own prompts are refused

A site can make the browser ask for something: a permission, a download, a saved password or card, an extension, a sign-in or passkey, a payment,
the screen or a device.
Only a person should answer. No acting rule presses or closes such a prompt when the component recognizes it: the rule raises one
`PopupDismissFailed` with "refused to act on one of the browser's own prompts". A watch-only rule still reports it. JavaScript dialogs
(`alert`, `confirm`, `prompt`) are not prompts of this kind and are dismissed as usual.

The component recognizes them by names in the code of Edge, Chrome and Firefox (a class name or an ID), in every language.
It looks at the popup that your rule matched, and at what is in it and above it. A rule with a wide criterion, such as the role `pane`, can match
only the row of buttons of a prompt, and then the prompt is not recognized. A new browser version can have a prompt that is not in the list (Bluetooth, and an extension from a web store, were not measured), so **do not write a rule that matches one**. A page that uses the same class name for
its own dialog (such as `LoginView`) is refused too.

A **picture-in-picture window** of a page counts as a dialog for the `NativeDialog` scope: it has no minimize and maximize boxes. What is in it is the page's,
so a rule for windows refuses every window that holds a web page itself (`http`, `https`, `file`, `blob`, `data` or `about:blank`): it presses and closes nothing there, and
raises one `PopupDismissFailed`. A watch-only rule still reports the window. If the pages of a window cannot be read, the window is not refused.

### A press with an unclear result

A press can fail although the browser acted, for example with a time-out. Then **no other button** is pressed in that attempt. The handler looks at the popup
again: if it is gone, that is `PopupDismissed`; if it is still open, that is one failed attempt with the reason. When the browser certainly did not press (it
refused the call, or the button is gone, disabled or cannot be pressed), the next matching button is tried.

### Checkboxes and switches

Pressing a checkbox changes a setting, and can be a consent. In Firefox a press on its label does the same, so the label counts as the checkbox. A rule changes one only if it has the control's **whole** name, or its automation
ID, and only once for each popup. With a part of the name the rule ends in `PopupDismissFailed`.

## How a rule matches a popup

Five things can identify a popup, and **every one you set must match**; only `processName` is
required:

| Field | Compared against | Notes |
|---|---|---|
| `nameContains` | The popup element's UI Automation `Name`. | For a page overlay this is usually its accessible name (its `aria-label`, or its heading). |
| `automationIdContains` | The popup's `AutomationId`. Page overlay rules only. | **Best-effort for page content**: see below. |
| `roleContains` | The popup's `LocalizedControlType`, which is how UI Automation reports an ARIA role (for example `dialog`). | The most reliable way to say "any dialog", combined with a name. The text is localized, so it follows the Windows display language. |
| `messageContains` | The first non-empty text element inside the popup. | Read only when a rule needs it. See below. |
| `processName` | The owning process, with or without `.exe`. **Required for every rule.** | Typical values: `chrome`, `msedge`, `firefox`. An empty value (or `.exe` or spaces alone) is refused: "processName is required: name the browser process the rule applies to, for example chrome, msedge or firefox." |

All of them compare ignoring case and by substring, except the `processName` (whole name)
and the `targetAutomationId` (a whole-string, case-insensitive match). Leave any other field
empty (`""` or `null`) to not check it. The process is required because nothing in the component
can tell a browser from any other application: a rule that named none would be checked against
(and could act on) every window on the desktop, and a page overlay rule would sweep them all.
Name every browser you want covered with its own rule. **A process name alone is never enough**,
so a too-broad rule is refused:

- A native dialog rule needs at least one of `nameContains`, `messageContains` and `roleContains`;
  a native close rule needs `nameContains` or `messageContains`.
- A page overlay rule needs at least one of `roleContains`, `nameContains` and `automationIdContains`.

### Native rules refuse main-window-like windows

Because a `nameContains` can match the browser's own main window (a tab title containing the text), the
handler checks before acting. A close rule would end the whole browser; a dismiss-by-button rule would
search the window's whole subtree, which is the page, and press the first page control with that name.
So a native window that has a minimize or maximize box is a normal application window, not a JS or
system dialog, and **no native rule ever acts on it**, whether it would invoke or close. Instead the
rule raises one `PopupDismissFailed` (no retries, nothing searched or clicked) whose `Detail` is "refused
to act on a window that looks like a main application window; use a page-overlay rule (scope
PageOverlay) or a more specific rule". A style that cannot be read is treated the same way. A
watch-only rule is not an action and still reports such a window. The live checks confirm that each
browser's JS dialogs really lack the minimize/maximize boxes.

### A page overlay belongs to its window's process

`processName` on a page overlay rule is compared with the process of the browser window the overlay was
found in, not the process a page element reports for itself (UI Automation can report a renderer
process there). The same window's identity (process ID and name) is used for the check that never touches the automation's
own popups, and for `ProcessName` and `ProcessId` of the overlay's [events](Events.md#the-data-of-the-popup-events).

### Always name the process and set enough to be specific

- **Always set `processName`.** It is required (see above), and it is the only thing that keeps a rule
  away from the rest of the desktop. Use one rule per browser you want covered.
- A **native dialog** rule is checked against every window of the process it names, not only
  dialogs, so a rule that names only `chrome` could match the browser's main window (which
  an acting rule then refuses, see above). That is why a process-only rule is refused: add a
  `messageContains`, a `nameContains` or a `roleContains` (a close rule needs a name or message).
- A **page overlay** rule is checked against every element the bounded walk visits, not only
  elements that look like dialogs. A rule with only `nameContains: "Accept"` can match the
  Accept button itself rather than the banner around it. Set `roleContains` (for example
  `"dialog"`) together with a `nameContains` or `messageContains` that describes the
  container, and use `targetElementName` for the button. A rule with only a process name (or
  only a message) is refused, because it would match every element on the page.
- **A `nameContains`-only rule can match the popup's own button.** The button inside a popup is
  a candidate too, so `nameContains: "Accept"` may match the button rather than the dialog around
  it, for a native dialog as well as an overlay. Add `roleContains` (for example `dialog`) to
  pin the rule to the container.

### How `messageContains` reads the message

- **The text is matched literally.** No wildcards, no regular expressions.
- **Only one text element is read: the first non-empty one** the popup lists among its
  descendants (a small bounded search). Text in a later element is never seen, so if a popup
  has a heading and a separate body line, `messageContains` matches the heading only.
- **It does not see the question of an `alert`, `confirm` or `prompt`**: the first text there is the heading, for example
  `intranet.example says`. So a rule cannot tell two `confirm` questions of one site apart: it answers both.
- **It is read last when choosing a rule**, only for a rule that has `messageContains` and
  whose other criteria already matched, and at most once per popup however many rules use it.
  Reading it is a call into the browser, so set `nameContains` or `roleContains` too (an overlay
  rule needs one of them anyway).

## How an element is pressed

A close rule closes the dialog's window through its UI Automation window pattern. Each other dismiss rule *invokes* its element. "Invoke" tries the element's invoke pattern and, for a control that only exposes a toggle,
its toggle pattern (see [Checkboxes and switches](#checkboxes-and-switches)). An element that supports neither ends as a `PopupDismissFailed` whose
`Detail` says so.

## Worked recipes

### Dismiss a Chrome `confirm()` by clicking OK

```csharp
// Once, before the long step. Edge and Chrome draw the dialog inside the browser window, so it is a page overlay.
browserInterrupt.AddPageOverlayDismissRuleByName(
    "confirm-ok", nameContains: "intranet.example says", messageContains: "", processName: "chrome",
    targetElementName: "OK", out _, roleContains: "dialog");
browserInterrupt.SetRuleSites("confirm-ok", "intranet.example", out _);
browserInterrupt.Start(out string message);
```

This answers OK to **every** `alert`, `confirm` and `prompt` of that site while the rule is on, whatever the question is. Have it on only
around the step that needs it.

The *Leave site?* (`beforeunload`) question is a window of its own, and its button is `Leave`:

```csharp
browserInterrupt.AddNativeDialogDismissRuleByName(
    "leave-site", nameContains: "Leave site?", messageContains: "", processName: "chrome",
    targetElementName: "Leave", out _);
```

### Dismiss a cookie banner by button name

```csharp
// The banner is an in-page overlay with an accessible name containing "cookies".
browserInterrupt.AddPageOverlayDismissRuleByName(
    "cookie-banner", nameContains: "cookies", messageContains: "", processName: "msedge",
    targetElementName: "Accept all", out _, roleContains: "dialog");
```

If the banner is not marked up as a dialog, drop `roleContains` but keep a specific
`nameContains` or `messageContains`. If the button has a stable `id` that shows up in UI
Automation, `AddPageOverlayDismissRuleByAutomationId` is less fragile than matching text
(pass `automationIdContains` to select the overlay by its own stable ID as well),
but see the caveat below.

### Watch-only: find out what a real page shows

```csharp
browserInterrupt.AddNativeDialogWatchOnlyRule("any-chrome-dialog", "", "", "chrome", out _, roleContains: "dialog");
browserInterrupt.AddPageOverlayWatchOnlyRule("any-chrome-dialog-role", "", "", "chrome", out _, roleContains: "dialog");
browserInterrupt.Start(out _);
// ... run the automation normally ...
browserInterrupt.GetLogJson(100, out string json, out _);   // name, role, message, process of everything matched
```

The first rule reports every window of the browser process whose role contains `dialog`,
which may include more than JavaScript dialogs, so it can be noisy: use it only for discovery.
(A process name alone is refused for a native rule. If nothing appears, the browser may report
another role; try a `nameContains` from the dialog's title instead.) Then replace them with specific dismiss rules built from the names and roles the log shows.

## Finding the names and roles to use

A rule can only match what the browser exposes to UI Automation, so look at the real tree
before writing it.

- The watch-only rule above logs the `name`, `role` and `message` of the popup itself.
- [UIAutomationUtils](../../uiautomationutils/README.md) can list the elements under the
  browser window (`GetDescendantsSummaryJson`) with their names, automation IDs and control
  types, so you can find the button to invoke inside a popup.
- **Accessibility Insights for Windows** or the older **Inspect.exe** show the live tree
  with names, automation IDs, control types and patterns; point them at the open popup.
- Turn the browser's accessibility support on if the tree looks empty: Chromium builds its
  tree lazily, and the first query against a fresh tab can be slow or sparse.

### Caveats specific to UI Automation and browsers

- **`AutomationId` is best-effort for page content.** Chromium does not guarantee that a
  page's DOM `id` or `data-*` attributes reach UI Automation. It is far more dependable for
  the buttons of a native dialog than for elements of a web page, so match page elements by
  name and role first.
- **Names and roles are localized text.** `roleContains: "dialog"` and a button named
  `OK` follow the browser's and Windows' display language; a machine in another language
  needs the local text (or an automation ID).
- **A JS `alert`/`confirm`/`prompt` is not a window of its own in Edge, Chrome and Firefox** (measured). They draw it inside the
  browser window, so a `NativeDialog` rule never sees it. Use a `PageOverlay` rule with `roleContains: "dialog"`. Its name is
  the address of the page and "says", for example `intranet.example says`; in Firefox `The page at http://intranet.example says:`. The question before leaving a page (`beforeunload`) **is** a window of its own,
  "Leave site?", with the buttons `Leave` and `Cancel`, in Edge and Chrome: use a `NativeDialog` rule.
- **A dialog in an iframe is found and pressed**, also when the iframe is of another site (measured in Edge, Chrome and Firefox), unless
  the rule has a [list of sites](#limit-a-rule-to-a-site).
- **A browser that does not expose UI Automation cannot be matched at all**, and a headless
  browser has no UI Automation tree.

## Order: the first match wins

Rules are tried in the order you added them. A watch-only rule placed *before* a dismiss
rule for the same popup will report it and stop there, so the dismiss rule never runs. Put
specific rules before general ones.

## What a rule cannot match

- **Anything in a browser that does not expose UI Automation**, or in a headless browser.
- **A popup drawn outside the browser's accessibility tree**, such as a canvas-only
  overlay: nothing in it is an element a rule can see.
- **Popups of the automation's own process** are never touched.
- **An ordinary Windows dialog** (a message box, a file dialog): use
  [InterruptUtils](../../interruptutils/README.md) or [DialogUtils](../../dialogutils/README.md).
