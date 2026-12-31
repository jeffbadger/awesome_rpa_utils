# Actions

[Find a method](../../../CrossReference.md#uiautomationutils) · [Exact signatures](../README.md) · [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages) · [All pages](README.md)

**An element reference can go stale at any time** (the underlying UI
  closed, its control was removed, etc.) - property/action/take-lookup
  calls on a stale element throw `ElementNotAvailableException`, so all
  find/property/action methods catch it and report it via `message` (+ a
  `false` return) instead of throwing. Re-find the element (or check
  `IsElementAvailable` first) rather than caching a reference across a
  long-running automation step, the same caution `WindowUtils` already
  gives for raw window handles.

A null element or an unsupported pattern (for example, toggling a plain button) returns `false` with a message. A state query returns the actual state when it succeeds.

**On this page:** [Invoke](#invoke) · [SetValue](#setvalue) · [GetValue](#getvalue) · [Toggle](#toggle) · [IsToggledSimple](#istoggledsimple) · [IsToggled](#istoggled) · [Expand](#expand) · [Collapse](#collapse) · [Select](#select) · [IsSelectedSimple](#isselectedsimple) · [IsSelected](#isselected)

## Invoke

Invokes an element (click-equivalent for buttons/menu items) via InvokePattern.<br>
**In:** element<br>
**Out:** success and `message`

**Example.**

```csharp
uia.Invoke(saveButton, out _);
```

An action on a window that does not answer is not started: the method returns `false`
after 30 seconds. When the action has started, it has no limit. For example, `Invoke` can
wait until a dialog that it opened is closed.

```csharp
if (!uia.Invoke(saveButton, out string message))
{
    Logger.Warn($"Invoke failed: {message}");
}
```

**Limits**

- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- This method takes an element and cannot recheck the original selector. The pre-action check can time out after 30 seconds. An action that starts has no time limit. An invoked dialog can hold the caller until it closes.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## SetValue

Sets an element's value via ValuePattern.<br>
**In:** element, value<br>
**Out:** success and `message`

**Example.**

```csharp
uia.SetValue(usernameField, "jbadger", out _);
uia.GetValue(usernameField, out string current, out _);
```

`SetValue` returns `true` when the program accepted the call. The field can still
change or cut the text, for example a date, so read it again when the exact text matters.

`GetValue` does not read a password field: it returns `false`, `null` and a message.
It asks the program if the field is one, and a program can give a false answer.

**Limits**

- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- This method takes an element and cannot recheck the original selector. The pre-action check can time out after 30 seconds. An action that starts has no time limit. An invoked dialog can hold the caller until it closes.
- `true` means the program accepted the call. It may change or shorten the text. Read it back if the exact value matters. A browser may still show the old text immediately after a write, so wait before reading. Password fields cannot be verified this way.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetValue

Gets an element's value via ValuePattern.<br>
**In:** element<br>
**Out:** value, `message`

**Example.**

```csharp
uia.GetValue(element, out string value, out string message);
```

**Limits**

- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- A declared password field returns `false`, a null value and a message. A provider can misreport the field, and “Show password” exposes ordinary text. Password fields can still be set.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## Toggle

Toggles an element (e.g. a checkbox) via TogglePattern.<br>
**In:** element<br>
**Out:** success and `message`

**Example.**

```csharp
if (!uia.IsToggled(rememberMeCheckbox, out bool querySucceeded, out _) && querySucceeded)
{
    uia.Toggle(rememberMeCheckbox, out _);
}
```

**Limits**

- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- This method takes an element and cannot recheck the original selector. The pre-action check can time out after 30 seconds. An action that starts has no time limit. An invoked dialog can hold the caller until it closes.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsToggledSimple

Reports whether the element is toggled on.<br>
**In:** element<br>
**Out:** returns the state. A non-null `message` indicates failure.

**Example.**

```csharp
bool state = uia.IsToggledSimple(element, out string message);
```

**Limits**

- The result is the actual state. `message` contains text on failure.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsToggled

Reports whether the element is toggled on.<br>
**In:** element<br>
**Out:** returns the state, with `querySucceeded` and `message`. A failed query sets `querySucceeded` to `false`.

**Example.**

`IsToggled`/`IsSelected` are the `querySucceeded`-output overloads of
`IsToggledSimple`/`IsSelectedSimple` that make the existing null-message
convention explicit as a Boolean:

```csharp
if (!uia.IsToggled(rememberMeCheckbox, out bool querySucceeded, out string message))
{
    if (!querySucceeded)
        Logger.Error($"Could not check the checkbox state: {message}");
    // else: querySucceeded is true and the checkbox is genuinely unchecked.
}
```

**Limits**

- The result is the actual state. `querySucceeded` is `false` on failure.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## Expand

Expands an element (e.g. a combo box or tree node) via ExpandCollapsePattern.<br>
**In:** element<br>
**Out:** success and `message`

**Example.**

```csharp
uia.Expand(treeNode, out _);
if (uia.FindByName(treeNode, "Documents", out AutomationElement child, out _))
{
    uia.Select(child, out _);
}
```

**Limits**

- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- This method takes an element and cannot recheck the original selector. The pre-action check can time out after 30 seconds. An action that starts has no time limit. An invoked dialog can hold the caller until it closes.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## Collapse

Collapses an element via ExpandCollapsePattern.<br>
**In:** element<br>
**Out:** success and `message`

**Example.**

```csharp
uia.Collapse(element, out string message);
```

**Limits**

- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- This method takes an element and cannot recheck the original selector. The pre-action check can time out after 30 seconds. An action that starts has no time limit. An invoked dialog can hold the caller until it closes.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## Select

Selects an element (e.g. a list item) via SelectionItemPattern.<br>
**In:** element<br>
**Out:** success and `message`

**Example.**

```csharp
uia.Select(element, out string message);
```

**Limits**

- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- This method takes an element and cannot recheck the original selector. The pre-action check can time out after 30 seconds. An action that starts has no time limit. An invoked dialog can hold the caller until it closes.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsSelectedSimple

Reports whether the element is selected.<br>
**In:** element<br>
**Out:** returns the state. A non-null `message` indicates failure.

**Example.**

```csharp
bool state = uia.IsSelectedSimple(element, out string message);
```

**Limits**

- The result is the actual state. `message` contains text on failure.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsSelected

Reports whether the element is selected.<br>
**In:** element<br>
**Out:** returns the state, with `querySucceeded` and `message`. A failed query sets `querySucceeded` to `false`.

**Example.**

```csharp
bool state = uia.IsSelected(element, out bool querySucceeded, out string message);
```

**Limits**

- The result is the actual state. `querySucceeded` is `false` on failure.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)
