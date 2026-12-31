# One-Shot (Window-Handle-Scoped)

[Find a method](../../../CrossReference.md#uiautomationutils) · [Exact signatures](../README.md) · [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages) · [All pages](README.md)

These methods take a window handle directly and do the
`FromWindowHandle` → find/act step internally, so a Pega automation does not
need to retain an intermediate `AutomationElement` proxy between steps for
the common single-step case. They complement, not replace, the composable
`Find`/`Properties`/`Actions` API - reach for the composable API when you
need to search more than once against the same element, or need the element
itself for a follow-up call these one-shots don't cover.

Every method here returns `bool` with an `out string message` - never
throws, including for a zero/invalid window handle.

**Warning: the first match is used.** When more than one element has the name
or ID, these methods use the first one, and do not tell you that there are more.
In a browser window, a web page chooses its names and IDs, so it can put a
second `Pay` button or `Password` field before the real one.

- Prefer an exact name or an AutomationId. With `exactMatch: false`, `Accept` also matches `Accept marketing mail`.
- In Firefox and in classic windows, the label of a field is an element with the same name, before the field. `GetValueByName` and
  `SetValueByName` then return `false`. Use the ID.
- For a secret or a payment, first find a parent element that the page cannot copy, and search only in it:

```csharp
AutomationElement window = uia.FromWindowHandle(hWnd);
if (uia.FindByAutomationId(window, "LoginPanel", out AutomationElement panel, out string message)
    && uia.FindByName(panel, "Password", out AutomationElement field, out message))
{
    uia.SetValue(field, password, out message);
}
```

Directly before an action, these methods read the element again. When its name
or ID changed, when it is disabled, or when it left the window, nothing
happens and the method returns `false`.

A program that does not answer cannot hold the robot: the search and the last
look end after 30 seconds with `false`, and the action does not happen later.
The action itself has no time limit.

`descendantsOnly = true` (the default) searches the full subtree
(`TreeScope.Descendants`); `false` searches only immediate children
(`TreeScope.Children`).

Windows can reuse a handle for another window. Obtain it directly before each call.

**On this page:** [GetChildrenFromWindowHandle](#getchildrenfromwindowhandle) · [GetChildrenSummaryJsonFromWindowHandle](#getchildrensummaryjsonfromwindowhandle) · [GetDescendantsSummaryJsonFromWindowHandle](#getdescendantssummaryjsonfromwindowhandle) · [InvokeByAutomationId](#invokebyautomationid) · [SetValueByAutomationId](#setvaluebyautomationid) · [GetValueByAutomationId](#getvaluebyautomationid) · [InvokeByName](#invokebyname) · [SetValueByName](#setvaluebyname) · [GetValueByName](#getvaluebyname) · [SelectListItemByName](#selectlistitembyname) · [ToggleByName](#togglebyname) · [SelectByName](#selectbyname) · [IsToggledByName](#istoggledbyname) · [IsSelectedByName](#isselectedbyname) · [IsEnabledByName](#isenabledbyname)

## GetChildrenFromWindowHandle

Gets all immediate children of a top-level window from its handle, in one call - `FromWindowHandle` + `GetChildren` without the intermediate proxy.<br>
**In:** hWnd<br>
**Out:** children, `message`

**Example.**

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.GetChildrenFromWindowHandle(hWnd, out List<AutomationElement> children, out string message);
```

**Limits**

- An elevated window can return only part of its tree without warning. Even a readable name can contain text someone typed. Check before logging it.
- An empty list is a successful search with no results. Enumeration stops at 100,000 elements with `false` and a message.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetChildrenSummaryJsonFromWindowHandle

Lists the window’s immediate children and their names, IDs, classes, control types and bounds as JSON.<br>
**In:** hWnd<br>
**Out:** json, `message`

**Example.**

For designers without an `AutomationElement` collection proxy, the JSON
overload returns the same children summarized as a string:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
if (uia.GetChildrenSummaryJsonFromWindowHandle(hWnd, out string json, out string message))
{
    // Example JSON: [{"name":"...","automationId":"...","className":"...","controlType":"...","bounds":{...}}]
}
```

**Limits**

- When Windows uses password text as the box name, the result hides it as an empty name, including a label equal to that text. Other labels remain visible. Reading `Current.Name` directly can expose the password.
- Names in JSON may contain arbitrary text of unlimited length. Quotes are protected and `<`, `>` and `&` are escaped. After decoding, escape the text for its destination and check the JSON length before storing or logging it.
- An elevated window can return only part of its tree without warning. Even a readable name can contain text someone typed. Check before logging it.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetDescendantsSummaryJsonFromWindowHandle

Describes a window’s subtree as JSON with nested `children` arrays.<br>
**In:** hWnd [maxDepth = 5] [maxNodes = 500]<br>
**Out:** json, truncated, `message`

**Example.**

For an unfamiliar window whose full layout you don't know at all - not just
its immediate children - `GetDescendantsSummaryJsonFromWindowHandle`
recurses the whole subtree into the same JSON shape, nesting each element's
own children under a `children` array:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
if (uia.GetDescendantsSummaryJsonFromWindowHandle(hWnd, out string json, out bool truncated, out string message, maxDepth: 8))
{
    // Example JSON: [{"name":"...", ..., "children":[{"name":"...", ..., "children":[...]}]}]
    if (truncated)
        Logger.Warn("Node or time budget reached - result is a partial snapshot.");
}
```

**Limits**

- When Windows uses password text as the box name, the result hides it as an empty name, including a label equal to that text. Other labels remain visible. Reading `Current.Name` directly can expose the password.
- Names in JSON may contain arbitrary text of unlimited length. Quotes are protected and `<`, `>` and `&` are escaped. After decoding, escape the text for its destination and check the JSON length before storing or logging it.
- Depth ranges from 1 to 20 (default 5). Only the node budget (1 to 20,000, default 500) bounds a wide subtree. When that budget or about 27 seconds runs out, `truncated` identifies a partial snapshot.
- An elevated window can return only part of its tree without warning. Even a readable name can contain text someone typed. Check before logging it.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## InvokeByAutomationId

Finds a descendant of a window by AutomationId and invokes it, in one call.<br>
**In:** hWnd, automationId [descendantsOnly = true]<br>
**Out:** success and `message`

**Example.**

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.InvokeByAutomationId(hWnd, "SaveButton", out string message);
```

```csharp
if (!uia.InvokeByAutomationId(hWnd, "SaveButton", out string message))
{
    Logger.Warn($"Invoke failed: {message}");
}
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- The last check before acting rejects a changed name or ID, a disabled control, or a control that left the window. The control can still change after the check. A timed-out search never triggers a later action. Once started, the action has no time limit.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## SetValueByAutomationId

Finds a descendant of a window by AutomationId and sets its value, in one call.<br>
**In:** hWnd, automationId, value [descendantsOnly = true]<br>
**Out:** success and `message`

**Example.**

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.SetValueByAutomationId(hWnd, "UsernameField", "jbadger", out string message);
uia.GetValueByAutomationId(hWnd, "UsernameField", out string current, out message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- The last check before acting rejects a changed name or ID, a disabled control, or a control that left the window. The control can still change after the check. A timed-out search never triggers a later action. Once started, the action has no time limit.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- `true` means the program accepted the call. It may change or shorten the text. Read it back if the exact value matters. A browser may still show the old text immediately after a write, so wait before reading. Password fields cannot be verified this way.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetValueByAutomationId

Finds a descendant of a window by AutomationId and gets its value, in one call.<br>
**In:** hWnd, automationId [descendantsOnly = true]<br>
**Out:** value, `message`

**Example.**

```csharp
uia.GetValueByAutomationId(hWnd, "UsernameField", out string value, out string message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- A declared password field returns `false`, a null value and a message. A provider can misreport the field, and “Show password” exposes ordinary text. Password fields can still be set.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## InvokeByName

Finds a descendant of a window by its visible name and invokes it (e.g. clicks a button), in one call - for when only the control's on-screen text, not an AutomationId, is known.<br>
**In:** hWnd, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** success and `message`

**Example.**

For designers without an AutomationId to hand — only the button's visible
text — `InvokeByName` does the same thing, matched by `Name` instead:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.InvokeByName(hWnd, "Save", out string message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- The last check before acting rejects a changed name or ID, a disabled control, or a control that left the window. The control can still change after the check. A timed-out search never triggers a later action. Once started, the action has no time limit.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## SetValueByName

Finds a descendant of a window by its visible name and sets its value, in one call.<br>
**In:** hWnd, name, value [exactMatch = true] [descendantsOnly = true]<br>
**Out:** success and `message`

**Example.**

The `ByName` overloads match by visible name instead, for the same reason
as `InvokeByName` above:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.SetValueByName(hWnd, "Username", "jbadger", out string message);
uia.GetValueByName(hWnd, "Username", out string current, out message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- The last check before acting rejects a changed name or ID, a disabled control, or a control that left the window. The control can still change after the check. A timed-out search never triggers a later action. Once started, the action has no time limit.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- `true` means the program accepted the call. It may change or shorten the text. Read it back if the exact value matters. A browser may still show the old text immediately after a write, so wait before reading. Password fields cannot be verified this way.
- In Firefox and classic windows a label can precede the field with the same name. The call then returns `false`. Use the field’s AutomationId.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetValueByName

Finds a descendant of a window by its visible name and gets its value, in one call.<br>
**In:** hWnd, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** value, `message`

**Example.**

```csharp
uia.GetValueByName(hWnd, "Username", out string value, out string message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- A declared password field returns `false`, a null value and a message. A provider can misreport the field, and “Show password” exposes ordinary text. Password fields can still be set.
- In Firefox and classic windows a label can precede the field with the same name. The call then returns `false`. Use the field’s AutomationId.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## SelectListItemByName

Finds a combo box/list box/tree by name, expands it if needed, then finds and selects an item within it by name, in one call.<br>
**In:** hWnd, containerName, itemName [exactMatch = true] [descendantsOnly = true]<br>
**Out:** success and `message`

**Example.**

`SelectListItemByName` finds the container by name, expands it if the
control needs that before its items are reachable, then finds and selects
the item within it by name:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.SelectListItemByName(hWnd, "Country", "United States", out string message);
```

Equivalent to `FromWindowHandle` → `FindByName` (container) → `Expand` →
`FindByName` (item) → `Select` via the composable API — see
[Actions](Actions.md) for those individual methods if you need to act on the
container or item again afterward instead of just selecting once.

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- The last check before acting rejects a changed name or ID, a disabled control, or a control that left the window. The control can still change after the check. A timed-out search never triggers a later action. Once started, the action has no time limit.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## ToggleByName

Finds a descendant of a window by its visible name and toggles it (e.g. checks/unchecks a checkbox), in one call.<br>
**In:** hWnd, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** success and `message`

**Example.**

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.ToggleByName(hWnd, "Remember me", out string message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- The last check before acting rejects a changed name or ID, a disabled control, or a control that left the window. The control can still change after the check. A timed-out search never triggers a later action. Once started, the action has no time limit.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## SelectByName

Finds a descendant of a window by its visible name and selects it (e.g. switches to a tab, picks a radio button), in one call - use `SelectListItemByName` instead when the target needs a separate container name to find.<br>
**In:** hWnd, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** success and `message`

**Example.**

`SelectByName` selects a target found directly by its own name, without
needing a separate container name first - use it instead of
`SelectListItemByName` when the target (a tab, a radio button, a list item
you can already name uniquely) doesn't need a container lookup:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
uia.SelectByName(hWnd, "Advanced", out string message); // switches to the "Advanced" tab
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- The last check before acting rejects a changed name or ID, a disabled control, or a control that left the window. The control can still change after the check. A timed-out search never triggers a later action. Once started, the action has no time limit.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsToggledByName

Reports whether the first matching control is toggled on.<br>
**In:** hWnd, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** returns the state. A non-null `message` indicates failure.

**Example.**

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
bool isChecked = uia.IsToggledByName(hWnd, "Remember me", out string message);
bool isOnAdvancedTab = uia.IsSelectedByName(hWnd, "Advanced", out message);
bool canClickSave = uia.IsEnabledByName(hWnd, "Save", out message);
```

**Limits**

- The result is the actual state. `message` contains text on failure.
- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsSelectedByName

Reports whether the first matching control is selected.<br>
**In:** hWnd, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** returns the state. A non-null `message` indicates failure.

**Example.**

```csharp
bool state = uia.IsSelectedByName(hWnd, "Save", out string message);
```

**Limits**

- The result is the actual state. `message` contains text on failure.
- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsEnabledByName

Reports whether the first matching control is enabled.<br>
**In:** hWnd, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** returns the state. A non-null `message` indicates failure.

**Example.**

```csharp
bool state = uia.IsEnabledByName(hWnd, "Save", out string message);
```

**Limits**

- The result is the actual state. `message` contains text on failure.
- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)
