# Find

[Find a method](../../../CrossReference.md#uiautomationutils) · [Exact signatures](../README.md) · [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages) · [All pages](README.md)

`descendantsOnly = true` (the default) searches the full subtree
(`TreeScope.Descendants`); `false` searches only immediate children
(`TreeScope.Children`).

`FindByAutomationId`/`FindByName`/`FindByClassName`/`FindByControlType`/
`FindAllByControlType`/`GetChildren` return `bool` with an `out` result and
`out string message` — never throw. `FindBy*`'s `bool` means "found";
a normal miss gives `false` and a null `message`. A message can explain a search error.
When Windows denies access to the target window, a miss gives `false` with a message that the other program
possibly runs as administrator. The name can still be wrong. A search from `GetRootElement()` gives no such warning.

`FromPoint` and `FromWindowHandle` have no message. `GetChildren`, `FindAllByControlType` and the summaries
can succeed with only part of the window and give no warning.

The `FindBy*` methods give the first match. To see if there are more, look at the
result of `GetDescendantsSummaryJson`, or search in a smaller parent element.

A search ends after 30 seconds, and a list or a search for a part of a name after
100,000 elements. Then the method returns `false` with a message, never a short list.
An element that fails is skipped.
When the elements change during such a search, it starts again. After the third time it returns `false` with a message.

`false` with a `null` message does not prove that the element is missing. When only a part of a
program hangs, Windows can leave that part out of a search after about 15 seconds.

A search by name compares with the name that Windows gives. For a password box without a
name, that can be the text in it. So a search for that text can match, although `GetName`
and the summaries give an empty name for the box.

**On this page:** [GetRootElement](#getrootelement) · [FromWindowHandle](#fromwindowhandle) · [FromPoint](#frompoint) · [FindByAutomationId](#findbyautomationid) · [FindByName](#findbyname) · [FindByClassName](#findbyclassname) · [FindByControlType](#findbycontroltype) · [FindAllByControlType](#findallbycontroltype) · [GetChildren](#getchildren) · [GetElementCount](#getelementcount) · [GetElementAt](#getelementat) · [GetChildrenSummaryJson](#getchildrensummaryjson) · [GetDescendantsSummaryJson](#getdescendantssummaryjson)

## GetRootElement

Gets the desktop root element, or null on failure.<br>
**In:** nothing<br>
**Out:** returns an element or `null`, **no message**

**Example.**

```csharp
AutomationElement root = uia.GetRootElement();
if (root == null) return;
```

**Limits**

- For the robot’s own window, use `FromWindowHandle` or a one-shot method. Acting on an element found from the desktop root on the window’s own thread can block for a minute.
- `GetRootElement`, `FromWindowHandle` and `FromPoint` give `null` on failure, with no
reason. Check for `null`. For `FromWindowHandle`, `null` can mean that the handle is
invalid, or that UI Automation failed. If you need the reason, use a one-shot method
such as `GetChildrenFromWindowHandle` or `InvokeByAutomationId`: its `message` says it.
When two threads make the first UI Automation call of the process at the same time, one of
them can get `null`. A later call works.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## FromWindowHandle

Gets the UI Automation element for a window handle, or null on failure.<br>
**In:** hWnd<br>
**Out:** returns an element or `null`, **no message**

**Example.**

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
AutomationElement settingsWindow = uia.FromWindowHandle(hWnd);
if (settingsWindow == null)
{
    // The handle is zero or invalid, or UI Automation failed.
}
```

**Limits**

- `GetRootElement`, `FromWindowHandle` and `FromPoint` give `null` on failure, with no
reason. Check for `null`. For `FromWindowHandle`, `null` can mean that the handle is
invalid, or that UI Automation failed. If you need the reason, use a one-shot method
such as `GetChildrenFromWindowHandle` or `InvokeByAutomationId`: its `message` says it.
When two threads make the first UI Automation call of the process at the same time, one of
them can get `null`. A later call works.
- There is no access warning.
- Windows can reuse a handle for another window. Obtain it immediately before use.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## FromPoint

Gets the UI Automation element at a screen point, or null on failure.<br>
**In:** x, y<br>
**Out:** returns an element or `null`, **no message**

**Example.**

```csharp
mouse.GetX(out int x, out _);
mouse.GetY(out int y, out _);
AutomationElement hovered = uia.FromPoint(x, y);
```

**Limits**

- `GetRootElement`, `FromWindowHandle` and `FromPoint` give `null` on failure, with no
reason. Check for `null`. For `FromWindowHandle`, `null` can mean that the handle is
invalid, or that UI Automation failed. If you need the reason, use a one-shot method
such as `GetChildrenFromWindowHandle` or `InvokeByAutomationId`: its `message` says it.
When two threads make the first UI Automation call of the process at the same time, one of
them can get `null`. A later call works.
- There is no access warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## FindByAutomationId

Finds a descendant (or child) element by its AutomationId.<br>
**In:** parent, automationId [descendantsOnly = true]<br>
**Out:** element, `message`

**Example.**

```csharp
if (uia.FindByAutomationId(settingsWindow, "SaveButton", out AutomationElement saveButton, out _))
{
    uia.Invoke(saveButton, out _);
}
```

```csharp
if (!uia.FindByAutomationId(settingsWindow, "SaveButton", out AutomationElement saveButton, out string message))
{
    if (message != null)
        Logger.Warn($"Search failed: {message}");
    // A miss can also mean that Windows omitted a hung part of the window.
}
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A miss returns `false` with a null `message`. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## FindByName

Finds a descendant (or child) element by its Name (exact or substring match).<br>
**In:** parent, name [exactMatch = true] [descendantsOnly = true]<br>
**Out:** element, `message`

**Example.**

```csharp
uia.FindByName(settingsWindow, "Dark mode", out AutomationElement darkModeToggle, out _, exactMatch: false);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A miss returns `false` with a null `message`. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- A search can match the password itself when Windows uses the text in an unlabeled box as its name.
- Lists and substring searches inspect at most 100,000 elements. Individual failures are skipped. A changing tree restarts the search. After the third change or when a limit is exceeded, the call fails with a message instead of returning a short list.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## FindByClassName

Finds a descendant (or child) element by its window class name.<br>
**In:** parent, className [descendantsOnly = true]<br>
**Out:** element, `message`

**Example.**

```csharp
uia.FindByClassName(parent, "Edit", out AutomationElement element, out string message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A miss returns `false` with a null `message`. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## FindByControlType

Finds the first descendant (or child) element of the given control type.<br>
**In:** parent, controlType [descendantsOnly = true]<br>
**Out:** element, `message`

**Example.**

```csharp
uia.FindByControlType(parent, UiControlType.Button, out AutomationElement element, out string message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- A miss returns `false` with a null `message`. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- `FindByControlType`/`FindAllByControlType` only cover the 26 control
  types in `UiControlType` (including `DataGrid`/`DataItem`/`Group`/
  `Header`/`Slider`/`Spinner`/`ToolBar` for common business-application
  controls) - advanced/rare UIA patterns (Grid, Table, Scroll, Text range,
  MultipleView) are out of scope for this component; those elements can
  still be found by `FindByAutomationId`/`FindByName`/`FindByClassName`.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## FindAllByControlType

Finds every descendant (or child) element of the given control type.<br>
**In:** parent, controlType [descendantsOnly = true]<br>
**Out:** elements, `message`

**Example.**

```csharp
uia.FindAllByControlType(settingsWindow, UiControlType.CheckBox, out List<AutomationElement> checkboxes, out _);
```

**Limits**

- An elevated window can return only part of its tree without warning. Even a readable name can contain text someone typed. Check before logging it.
- An empty list is a successful search with no results.
- `FindByControlType`/`FindAllByControlType` only cover the 26 control
  types in `UiControlType` (including `DataGrid`/`DataItem`/`Group`/
  `Header`/`Slider`/`Spinner`/`ToolBar` for common business-application
  controls) - advanced/rare UIA patterns (Grid, Table, Scroll, Text range,
  MultipleView) are out of scope for this component; those elements can
  still be found by `FindByAutomationId`/`FindByName`/`FindByClassName`.
- Lists and substring searches inspect at most 100,000 elements. Individual failures are skipped. A changing tree restarts the search. After the third change or when a limit is exceeded, the call fails with a message instead of returning a short list.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetChildren

Gets all immediate children of an element.<br>
**In:** parent<br>
**Out:** children, `message`

**Example.**

`GetChildren` returns every immediate child of an element - combined with
`FromWindowHandle`, this finds a top-level window and lists everything
directly inside it:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
AutomationElement settingsWindow = uia.FromWindowHandle(hWnd);
uia.GetChildren(settingsWindow, out List<AutomationElement> children, out _);
```

`UIAutomationUtils - One-Shot` category methods do this in a single call - see
[OneShot.md](OneShot.md).

**Limits**

- An elevated window can return only part of its tree without warning. Even a readable name can contain text someone typed. Check before logging it.
- An empty list is a successful search with no results.
- Lists and substring searches inspect at most 100,000 elements. Individual failures are skipped. A changing tree restarts the search. After the third change or when a limit is exceeded, the call fails with a message instead of returning a short list.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetElementCount

Counts the elements in a result list for an indexed loop.<br>
**In:** elements<br>
**Out:** count, `message`

**Example.**

```csharp
uia.GetElementCount(elements, out int count, out string message);
```

## GetElementAt

Reads the element at a zero-based index in a result list.<br>
**In:** elements, index<br>
**Out:** element, `message`

**Example.**

`GetElementCount`/`GetElementAt` work on any `List<AutomationElement>` from
`GetChildren` or `FindAllByControlType`, for designers who would rather drive
a counted loop than iterate a collection proxy directly:

```csharp
uia.GetChildren(settingsWindow, out List<AutomationElement> children, out _);
uia.GetElementCount(children, out int count, out _);
for (int i = 0; i < count; i++)
{
    uia.GetElementAt(children, i, out AutomationElement child, out _);
    uia.GetName(child, out string name, out _);
    Logger.Info(name);
}
```

## GetChildrenSummaryJson

Lists each immediate child’s name, AutomationId, class, control type and bounds as JSON.<br>
**In:** parent<br>
**Out:** json, `message`

**Example.**

`GetChildrenSummaryJson` returns each child's Name, AutomationId, ClassName,
control type, and bounds as a single JSON string - useful when a designer
cannot construct an `AutomationElement`/collection proxy at all:

```csharp
uia.GetChildrenSummaryJson(settingsWindow, out string json, out _);
// Example JSON: [{"name":"...","automationId":"...","className":"...","controlType":"Button","bounds":{"left":0,"top":0,"width":0,"height":0}}]
```

**Limits**

- When Windows uses password text as the box name, the result hides it as an empty name, including a label equal to that text. Other labels remain visible. Reading `Current.Name` directly can expose the password.
- Names in JSON may contain arbitrary text of unlimited length. Quotes are protected and `<`, `>` and `&` are escaped. After decoding, escape the text for its destination and check the JSON length before storing or logging it.
- An elevated window can return only part of its tree without warning. Even a readable name can contain text someone typed. Check before logging it.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetDescendantsSummaryJson

Describes the subtree as JSON with a nested `children` array for each node.<br>
**In:** parent [maxDepth = 5] [maxNodes = 500]<br>
**Out:** json, truncated, `message`

**Example.**

`GetDescendantsSummaryJson` is the recursive version of
`GetChildrenSummaryJson` - it nests each element's own children under a
`children` array, so the JSON reflects the actual subtree shape instead of
only one level. Useful when you don't know a control's structure, or even
its depth, ahead of time:

```csharp
uia.GetDescendantsSummaryJson(settingsWindow, out string json, out bool truncated, out _, maxDepth: 8);
// Example JSON: [{"name":"...", ..., "children":[{"name":"...", ..., "children":[...]}]}]
```

`maxDepth` (1-20, default 5) bounds how many levels deep it recurses, but
that alone doesn't protect against a subtree that's wide rather than deep.
`maxNodes` (1-20000, default 500) bounds the total number of elements
included across the whole subtree - the real protection against a
browser-hosted control or similar with hundreds of children per level. If
`maxNodes` cuts the result short, `truncated` comes back `true` so the
automation knows the JSON is a partial snapshot, not the whole subtree. The same
happens when the summary takes longer than about 27 seconds.

The name of a password box is empty in both summaries when it is the text in the box (see
[Properties.md](Properties.md)).

The names in the JSON come from the other program. There is no length limit on a name,
even when the number of elements is limited. Check the JSON length before storing or logging it.
Escape names before you put them
in an HTML page, a command or a log.

**Limits**

- When Windows uses password text as the box name, the result hides it as an empty name, including a label equal to that text. Other labels remain visible. Reading `Current.Name` directly can expose the password.
- Names in JSON may contain arbitrary text of unlimited length. Quotes are protected and `<`, `>` and `&` are escaped. After decoding, escape the text for its destination and check the JSON length before storing or logging it.
- Depth ranges from 1 to 20 (default 5). Only the node budget (1 to 20,000, default 500) bounds a wide subtree. When that budget or about 27 seconds runs out, `truncated` identifies a partial snapshot.
- An elevated window can return only part of its tree without warning. Even a readable name can contain text someone typed. Check before logging it.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)
