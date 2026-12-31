# UIAutomation

A Pega Robot Studio-ready component (`UIAutomationUtils`) that finds and
drives modern (WinUI3/UWP/WPF/browser-hosted) UI via Windows UI Automation
(UIA) - the controls that `WindowUtils`/`DialogUtils` can't see, since those
operate on native Win32 windows/controls by handle and window class.

- Target frameworks: `net8.0-windows`, `net10.0-windows`
- Namespace: `UIAutomation`
- Assembly: `UIAutomation`

New to this component and just want to click a button, read/set a text
field, or select a combo box item? Start with
[Documentation/CommonTasks.md](Documentation/CommonTasks.md). See the
[Documentation](Documentation/README.md) folder more broadly for real-world
usage examples of every method.

**Naming note:** every other component in this repo follows a
`<Name>Utils`/`<Name>Automation` pattern (e.g. `WindowUtils`/
`WindowAutomation`). Applying that literally here would produce the
redundant `UIAutomationUtils`/`UIAutomationAutomation` - so this component's
assembly/namespace is just `UIAutomation` (no trailing "Automation"), a
deliberate, documented one-off exception.

`FromWindowHandle` bridges a handle from `WindowUtils`/`DialogUtils` into
UIA; `FromPoint` bridges screen coordinates from `MouseUtils`. No project
references between components - this is the same duplication-over-coupling
tradeoff the rest of the repo makes.

## Types

### `UiControlType`
A common UI Automation control type, mapped internally to
`System.Windows.Automation.ControlType`: `Button`, `CheckBox`, `ComboBox`,
`Edit`, `Hyperlink`, `Image`, `List`, `ListItem`, `Menu`, `MenuItem`, `Pane`,
`RadioButton`, `Tab`, `TabItem`, `Text`, `Tree`, `TreeItem`, `Window`,
`DataGrid`, `DataItem`, `Group`, `Header`, `Slider`, `Spinner`, `ToolBar`,
`Custom`.

## Constructors

| Constructor | Description |
|---|---|
| `UIAutomationUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `UIAutomationUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Find

[Examples and limits](Documentation/Find.md)

| Method | Signature | Description |
|---|---|---|
| `GetRootElement` | `AutomationElement GetRootElement()` | Gets the desktop root element, or null on failure; never throws. |
| `FromWindowHandle` | `AutomationElement FromWindowHandle(IntPtr hWnd)` | Gets the UI Automation element for a window handle, or null on failure; never throws. |
| `FromPoint` | `AutomationElement FromPoint(int x, int y)` | Gets the UI Automation element at a screen point, or null on failure; never throws. |
| `FindByAutomationId` | `bool FindByAutomationId(AutomationElement parent, string automationId, out AutomationElement element, out string message, bool descendantsOnly = true)` | Finds a descendant (or child) element by its AutomationId. Returns True if found; never throws. |
| `FindByName` | `bool FindByName(AutomationElement parent, string name, out AutomationElement element, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant (or child) element by its Name (exact or substring match). Returns True if found; never throws. |
| `FindByClassName` | `bool FindByClassName(AutomationElement parent, string className, out AutomationElement element, out string message, bool descendantsOnly = true)` | Finds a descendant (or child) element by its window class name. Returns True if found; never throws. |
| `FindByControlType` | `bool FindByControlType(AutomationElement parent, UiControlType controlType, out AutomationElement element, out string message, bool descendantsOnly = true)` | Finds the first descendant (or child) element of the given control type. Returns True if found; never throws. |
| `FindAllByControlType` | `bool FindAllByControlType(AutomationElement parent, UiControlType controlType, out List<AutomationElement> elements, out string message, bool descendantsOnly = true)` | Finds every descendant (or child) element of the given control type. Returns True on success; never throws. |
| `GetChildren` | `bool GetChildren(AutomationElement parent, out List<AutomationElement> children, out string message)` | Gets all immediate children of an element. Returns True on success; never throws. |
| `GetElementCount` | `bool GetElementCount(List<AutomationElement> elements, out int count, out string message)` | Gets the number of elements in a list from `GetChildren`/`FindAllByControlType`, for designers who'd rather loop by scalar index. |
| `GetElementAt` | `bool GetElementAt(List<AutomationElement> elements, int index, out AutomationElement element, out string message)` | Gets the element at a given index in a list from `GetChildren`/`FindAllByControlType`. Pair with `GetElementCount` to drive the loop bound. |
| `GetChildrenSummaryJson` | `bool GetChildrenSummaryJson(AutomationElement parent, out string json, out string message)` | Same as `GetChildren`, summarized as a JSON array (name/automationId/className/controlType/bounds), for designers without an `AutomationElement` collection proxy. |
| `GetDescendantsSummaryJson` | `bool GetDescendantsSummaryJson(AutomationElement parent, out string json, out bool truncated, out string message, int maxDepth = 5, int maxNodes = 500)` | Same as `GetChildrenSummaryJson`, but recurses into each child's own children too, nesting them under a `children` array - for discovering a control's full layout without knowing its structure or depth ahead of time. `maxDepth` (1-20) bounds how deep it recurses; `maxNodes` (1-20000, default 500) bounds the total elements included - this, not `maxDepth`, is what protects against a *wide* subtree. `truncated` reports whether `maxNodes` cut the result short. |

`GetRootElement`, `FromWindowHandle` and `FromPoint` give `null` on failure, with no
reason. Check for `null`. For `FromWindowHandle`, `null` can mean that the handle is
invalid, or that UI Automation failed. If you need the reason, use a one-shot method
such as `GetChildrenFromWindowHandle` or `InvokeByAutomationId`: its `message` says it.
When two threads make the first UI Automation call of the process at the same time, one of
them can get `null`. A later call works.

`descendantsOnly = true` (the default) searches the full subtree
(`TreeScope.Descendants`); `false` searches only immediate children
(`TreeScope.Children`).

### One-Shot (Window-Handle-Scoped)

[Examples and limits](Documentation/OneShot.md)

| Method | Signature | Description |
|---|---|---|
| `GetChildrenFromWindowHandle` | `bool GetChildrenFromWindowHandle(IntPtr hWnd, out List<AutomationElement> children, out string message)` | Gets all immediate children of a top-level window from its handle, in one call - `FromWindowHandle` + `GetChildren` without the intermediate proxy. |
| `GetChildrenSummaryJsonFromWindowHandle` | `bool GetChildrenSummaryJsonFromWindowHandle(IntPtr hWnd, out string json, out string message)` | Same, summarized as JSON. |
| `GetDescendantsSummaryJsonFromWindowHandle` | `bool GetDescendantsSummaryJsonFromWindowHandle(IntPtr hWnd, out string json, out bool truncated, out string message, int maxDepth = 5, int maxNodes = 500)` | Same as `GetChildrenSummaryJsonFromWindowHandle`, but recurses the full subtree via `GetDescendantsSummaryJson`. |
| `InvokeByAutomationId` | `bool InvokeByAutomationId(IntPtr hWnd, string automationId, out string message, bool descendantsOnly = true)` | Finds a descendant of a window by AutomationId and invokes it, in one call. |
| `SetValueByAutomationId` | `bool SetValueByAutomationId(IntPtr hWnd, string automationId, string value, out string message, bool descendantsOnly = true)` | Finds a descendant of a window by AutomationId and sets its value, in one call. |
| `GetValueByAutomationId` | `bool GetValueByAutomationId(IntPtr hWnd, string automationId, out string value, out string message, bool descendantsOnly = true)` | Finds a descendant of a window by AutomationId and gets its value, in one call. |
| `InvokeByName` | `bool InvokeByName(IntPtr hWnd, string name, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and invokes it (e.g. clicks a button), in one call - for when only the control's on-screen text, not an AutomationId, is known. |
| `SetValueByName` | `bool SetValueByName(IntPtr hWnd, string name, string value, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and sets its value, in one call. |
| `GetValueByName` | `bool GetValueByName(IntPtr hWnd, string name, out string value, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and gets its value, in one call. |
| `SelectListItemByName` | `bool SelectListItemByName(IntPtr hWnd, string containerName, string itemName, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a combo box/list box/tree by name, expands it if needed, then finds and selects an item within it by name, in one call. |
| `ToggleByName` | `bool ToggleByName(IntPtr hWnd, string name, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and toggles it (e.g. checks/unchecks a checkbox), in one call. |
| `SelectByName` | `bool SelectByName(IntPtr hWnd, string name, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and selects it (e.g. switches to a tab, picks a radio button), in one call - use `SelectListItemByName` instead when the target needs a separate container name to find. |
| `IsToggledByName` | `bool IsToggledByName(IntPtr hWnd, string name, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and returns True if it's toggled On, in one call. |
| `IsSelectedByName` | `bool IsSelectedByName(IntPtr hWnd, string name, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and returns True if it's selected, in one call. |
| `IsEnabledByName` | `bool IsEnabledByName(IntPtr hWnd, string name, out string message, bool exactMatch = true, bool descendantsOnly = true)` | Finds a descendant of a window by its visible name and returns True if it's enabled, in one call. |

### Properties

[Examples and limits](Documentation/Properties.md)

| Method | Signature | Description |
|---|---|---|
| `GetName` | `bool GetName(AutomationElement element, out string name, out string message)` | Gets an element's Name property. Returns True on success; never throws. |
| `GetAutomationId` | `bool GetAutomationId(AutomationElement element, out string automationId, out string message)` | Gets an element's AutomationId property. Returns True on success; never throws. |
| `GetClassName` | `bool GetClassName(AutomationElement element, out string className, out string message)` | Gets an element's window class name. Returns True on success; never throws. |
| `GetControlTypeName` | `bool GetControlTypeName(AutomationElement element, out string controlTypeName, out string message)` | Gets a friendly name for an element's control type (e.g. "Button"); `false` + message if the element reports no ControlType. |
| `GetBoundingRectangleAsRectangle` | `bool GetBoundingRectangleAsRectangle(AutomationElement element, out Rectangle bounds, out string message)` | Gets an element's screen-space bounding rectangle; `false` (+ message) if the element has no on-screen bounding rectangle. |
| `GetBoundingRectangle` | `bool GetBoundingRectangle(AutomationElement element, out int left, out int top, out int width, out int height, out string message)` | Same, as scalar left/top/width/height outputs for designers without a `Rectangle` proxy. |
| `IsEnabledSimple` | `bool IsEnabledSimple(AutomationElement element, out string message)` | Returns True if the element is enabled. Never throws. |
| `IsEnabled` | `bool IsEnabled(AutomationElement element, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output equivalent to `message == null`, for designers who'd rather branch on a Boolean. |
| `IsOffscreenSimple` | `bool IsOffscreenSimple(AutomationElement element, out string message)` | Returns True if the element is offscreen. Never throws. |
| `IsOffscreen` | `bool IsOffscreen(AutomationElement element, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output equivalent to `message == null`. |
| `IsElementAvailable` | `bool IsElementAvailable(AutomationElement element)` | Returns True if the element is still available (its underlying UI hasn't gone away). |

### Actions

[Examples and limits](Documentation/Actions.md)

| Method | Signature | Description |
|---|---|---|
| `Invoke` | `bool Invoke(AutomationElement element, out string message)` | Invokes an element (click-equivalent for buttons/menu items) via InvokePattern. Returns True on success; never throws. |
| `SetValue` | `bool SetValue(AutomationElement element, string value, out string message)` | Sets an element's value via ValuePattern. Returns True on success; never throws. |
| `GetValue` | `bool GetValue(AutomationElement element, out string value, out string message)` | Gets an element's value via ValuePattern. Returns True on success; never throws. |
| `Toggle` | `bool Toggle(AutomationElement element, out string message)` | Toggles an element (e.g. a checkbox) via TogglePattern. Returns True on success; never throws. |
| `IsToggledSimple` | `bool IsToggledSimple(AutomationElement element, out string message)` | Returns True if a toggleable element is currently On. Never throws. |
| `IsToggled` | `bool IsToggled(AutomationElement element, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output equivalent to `message == null`. |
| `Expand` | `bool Expand(AutomationElement element, out string message)` | Expands an element (e.g. a combo box or tree node) via ExpandCollapsePattern. Returns True on success; never throws. |
| `Collapse` | `bool Collapse(AutomationElement element, out string message)` | Collapses an element via ExpandCollapsePattern. Returns True on success; never throws. |
| `Select` | `bool Select(AutomationElement element, out string message)` | Selects an element (e.g. a list item) via SelectionItemPattern. Returns True on success; never throws. |
| `IsSelectedSimple` | `bool IsSelectedSimple(AutomationElement element, out string message)` | Returns True if a selectable element is currently selected. Never throws. |
| `IsSelected` | `bool IsSelected(AutomationElement element, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output equivalent to `message == null`. |

### Wait

[Examples and limits](Documentation/Wait.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForElementByAutomationIdSimple` | `bool WaitForElementByAutomationIdSimple(AutomationElement parent, string automationId, int timeoutMs, int pollIntervalMs, out AutomationElement element, out string message)` | Polls for a descendant element matching the given AutomationId until it appears or the timeout elapses. `message` is only set if a real argument error aborted the poll early. Never throws. |
| `WaitForElementByAutomationId` | `bool WaitForElementByAutomationId(AutomationElement parent, string automationId, int timeoutMs, int pollIntervalMs, out AutomationElement element, out bool timedOut, out string message)` | Same, plus a `timedOut` output so the automation can branch on timeout vs. a real argument error without a null-message test. |
| `WaitForElementByNameSimple` | `bool WaitForElementByNameSimple(AutomationElement parent, string name, bool exactMatch, int timeoutMs, int pollIntervalMs, out AutomationElement element, out string message)` | Polls for a descendant element matching the given Name until it appears or the timeout elapses. `message` is only set if a real argument error aborted the poll early. Never throws. |
| `WaitForElementByName` | `bool WaitForElementByName(AutomationElement parent, string name, bool exactMatch, int timeoutMs, int pollIntervalMs, out AutomationElement element, out bool timedOut, out string message)` | Same, plus a `timedOut` output. |

### Visual

[Examples and limits](Documentation/Visual.md)

| Method | Signature | Description |
|---|---|---|
| `HighlightElement` | `bool HighlightElement(AutomationElement element, out string message, int flashes = 3, int flashMs = 200, int lineWidth = 3, int colorRef = 0x0000FF)` | Flashes an inverting rectangle around an element to visually confirm which on-screen element it corresponds to. Returns True on success; never throws. |
| `HighlightElement` | `bool HighlightElement(AutomationElement element, int red, int green, int blue, out string message, int flashes = 3, int flashMs = 200, int lineWidth = 3)` | Same, as RGB color components (0-255 each) instead of a packed colorRef. |
| `HighlightElement` | `bool HighlightElement(AutomationElement element, Color color, out string message, int flashes = 3, int flashMs = 200, int lineWidth = 3)` | Same, taking a `System.Drawing.Color`. |

## Safe use: other programs and web pages

Another program chooses the names, IDs, number and answers of its elements. In a browser window, the web page does.

- **The first match is used.** When more than one element has the name or ID, all methods that take a name or ID use the first one
  in the window, without a warning. A web page or a program can put a second `Pay` button, or a second field with the same label, before
  the real one. `SetValueByName` can then type a secret into the wrong field.
  - With `exactMatch: false`, any element whose name contains the text can match: `Accept` also matches `Accept marketing mail`.
  - Safer: use an exact name or an AutomationId, and search in a smaller part of the window. Find a parent element first
    (`FindByAutomationId`), then use `FindByName` in it, then `Invoke` or `SetValue`. To see if there is more than one match, read
    `GetDescendantsSummaryJson`.
- **One last look before an action.** The one-shot methods read the element again directly before the action. When its name or ID does not
  match any more, when it is disabled, or when it left the window, nothing happens and they return `false`. `Invoke`, `SetValue` and
  the other methods that take an element do not know what you searched for, so they do not compare. A change after the last look is still
  possible.
- **Password fields.** `GetValue`, `GetValueByAutomationId` and `GetValueByName` return `false` and a message for a field that says it is
  a password field. A program can leave that out or say something else: then the value is read. A page that shows the password
  as plain text (`Show password`) is an ordinary field. You can still set the value of a password field.
- **The name of a password box.** When a box gives UI Automation no name, Windows uses the text in it: then the name is the password, also a typed one.
  That happens in programs with administrator rights, and in ordinary programs whose box has its own window class and no label that
  Windows finds (such as `TEdit` of Delphi). `GetName` then gives `true` and an empty name, and the JSON of the summaries has `"name":""`. A real
  label, such as `Secret`, is still given. A label that is the same as the text in the box is hidden too.
  - Code that reads `Current.Name` of an `AutomationElement` itself still gets the password. Use `GetName`.
  - A search by name still compares with what Windows gives, so a search for the password itself can match.
  - Any other program can still read this text from Windows.
- **`SetValue` returns `true` when the program accepted the call.** The field can still change or cut the text. When the exact text matters, read it
  again with `GetValue`. In a browser, a read directly after `SetValue` can still give the old text, so wait a moment first. Reading again does
  not work for a password field.
- **Programs with administrator rights.** If Windows denies access to a window, a failed action or pattern read can mention
  that the other program possibly runs as administrator. Check the rights of both programs and the name you searched for.
  A failed find or a timeout can give this warning alone in `message`. A wait still polls for the full time and sets `timedOut` to `true`.
  Searches from the desktop have no single target and give no such warning.
  `FromPoint` and `FromWindowHandle` have no message. `GetChildren`, `FindAllByControlType` and the summaries
  can succeed with only part of the window and give no warning. The names of elements can still be
  read in part. They are then the texts in the controls, such as what somebody typed in an ordinary field: think before you log them.
- **A window handle can be used again** by Windows for another window. Get the handle directly before you use it.
- **JSON of the summary methods:** `<`, `>` and `&` in a name are escaped, and a name cannot end its quotes. When you decode the JSON, the
  text is again what the other program chose: escape it before you put it in an HTML page, a command or a log.
  UIAutomationUtils sets no length limit on names in results or in JSON. Check the JSON length before storing or logging it.

### Limits

`HighlightElement` accepts a schedule of exactly 60 seconds. Leave some time for drawing and for Windows
to resume after each pause. Even an accepted schedule can return `false` if the deadline cuts a flash short.

| What | Limit | At the limit |
|---|---|---|
| A search or a read, with everything that a one-shot method does before its action | 30 seconds | `false` and a message |
| `Invoke`, `SetValue`, `Toggle`, `Select`, `Expand`, `Collapse` | The search before it has the limit. **The action itself has none**: `Invoke` can wait until a dialog that it opened is closed | |
| One search of a `WaitForElement...` method | The time that is left of `timeoutMs`, but at least 5 seconds | `timedOut` is `true` |
| Elements that `FindByName` with `exactMatch: false`, `FindAllByControlType` and `GetChildren` look at | 100,000 | `false` and a message, never a short list |
| `GetDescendantsSummaryJson` | `maxNodes`, `maxDepth` and about 27 seconds | `truncated` is `true` |
| `HighlightElement` (all overloads) | 60 seconds including pauses and 100 pixels for `lineWidth` | Both limits are inclusive. Exceeding either or cutting flashes short at the 60-second deadline returns `false` with a message |
| Calls that still wait for a program after their method returned | 16 | A new search or read returns `false` at once |

After the limit, the action never happens later: an action does not start before its search ended in time.

For a window of the robot itself, get the element with `FromWindowHandle`, or use the one-shot methods. An element that was found through
`GetRootElement` can make an action wait for a minute when the thread of that window runs it.

## Notes & Caveats

- Null elements, unsupported action patterns (such as toggling a plain button) and Win32 failures (such as `GetDC` during highlighting) return a human-readable reason through `message` on methods that expose it.
- **An element reference can go stale at any time** (the underlying UI
  closed, its control was removed, etc.) - property/action/take-lookup
  calls on a stale element throw `ElementNotAvailableException`, so all
  find/property/action methods catch it and report it via `message` (+ a
  `false` return) instead of throwing. Re-find the element (or check
  `IsElementAvailable` first) rather than caching a reference across a
  long-running automation step, the same caution `WindowUtils` already
  gives for raw window handles.
- **This component cannot be exercised without a real Windows desktop
  session and a real target application** - unlike some other components
  here, almost no part of this can be exercised on a non-Windows
  machine or without an actual UI to point it at. The `UIAutomation.Tests`
  project covers the input guards, and has tests with real windows that need
  a signed-in Windows desktop.
- **Methods with their own limits.** Read these before using the method.
  - Find: [`GetRootElement`](Documentation/Find.md#getrootelement), [`FromWindowHandle`](Documentation/Find.md#fromwindowhandle), [`FromPoint`](Documentation/Find.md#frompoint), [`FindByAutomationId`](Documentation/Find.md#findbyautomationid), [`FindByName`](Documentation/Find.md#findbyname), [`FindByClassName`](Documentation/Find.md#findbyclassname), [`FindByControlType`](Documentation/Find.md#findbycontroltype), [`FindAllByControlType`](Documentation/Find.md#findallbycontroltype), [`GetChildren`](Documentation/Find.md#getchildren), [`GetChildrenSummaryJson`](Documentation/Find.md#getchildrensummaryjson), [`GetDescendantsSummaryJson`](Documentation/Find.md#getdescendantssummaryjson)
  - One-Shot (Window-Handle-Scoped): [`GetChildrenFromWindowHandle`](Documentation/OneShot.md#getchildrenfromwindowhandle), [`GetChildrenSummaryJsonFromWindowHandle`](Documentation/OneShot.md#getchildrensummaryjsonfromwindowhandle), [`GetDescendantsSummaryJsonFromWindowHandle`](Documentation/OneShot.md#getdescendantssummaryjsonfromwindowhandle), [`InvokeByAutomationId`](Documentation/OneShot.md#invokebyautomationid), [`SetValueByAutomationId`](Documentation/OneShot.md#setvaluebyautomationid), [`GetValueByAutomationId`](Documentation/OneShot.md#getvaluebyautomationid), [`InvokeByName`](Documentation/OneShot.md#invokebyname), [`SetValueByName`](Documentation/OneShot.md#setvaluebyname), [`GetValueByName`](Documentation/OneShot.md#getvaluebyname), [`SelectListItemByName`](Documentation/OneShot.md#selectlistitembyname), [`ToggleByName`](Documentation/OneShot.md#togglebyname), [`SelectByName`](Documentation/OneShot.md#selectbyname), [`IsToggledByName`](Documentation/OneShot.md#istoggledbyname), [`IsSelectedByName`](Documentation/OneShot.md#isselectedbyname), [`IsEnabledByName`](Documentation/OneShot.md#isenabledbyname)
  - Properties: [`GetName`](Documentation/Properties.md#getname), [`GetAutomationId`](Documentation/Properties.md#getautomationid), [`GetClassName`](Documentation/Properties.md#getclassname), [`GetControlTypeName`](Documentation/Properties.md#getcontroltypename), [`GetBoundingRectangleAsRectangle`](Documentation/Properties.md#getboundingrectangleasrectangle), [`GetBoundingRectangle`](Documentation/Properties.md#getboundingrectangle), [`IsEnabledSimple`](Documentation/Properties.md#isenabledsimple), [`IsEnabled`](Documentation/Properties.md#isenabled), [`IsOffscreenSimple`](Documentation/Properties.md#isoffscreensimple), [`IsOffscreen`](Documentation/Properties.md#isoffscreen), [`IsElementAvailable`](Documentation/Properties.md#iselementavailable)
  - Actions: [`Invoke`](Documentation/Actions.md#invoke), [`SetValue`](Documentation/Actions.md#setvalue), [`GetValue`](Documentation/Actions.md#getvalue), [`Toggle`](Documentation/Actions.md#toggle), [`IsToggledSimple`](Documentation/Actions.md#istoggledsimple), [`IsToggled`](Documentation/Actions.md#istoggled), [`Expand`](Documentation/Actions.md#expand), [`Collapse`](Documentation/Actions.md#collapse), [`Select`](Documentation/Actions.md#select), [`IsSelectedSimple`](Documentation/Actions.md#isselectedsimple), [`IsSelected`](Documentation/Actions.md#isselected)
  - Wait: [`WaitForElementByAutomationIdSimple`](Documentation/Wait.md#waitforelementbyautomationidsimple), [`WaitForElementByAutomationId`](Documentation/Wait.md#waitforelementbyautomationid), [`WaitForElementByNameSimple`](Documentation/Wait.md#waitforelementbynamesimple), [`WaitForElementByName`](Documentation/Wait.md#waitforelementbyname)
  - Visual: [`HighlightElement`](Documentation/Visual.md#highlightelement)
