# DialogAutomation

A Pega Robot Studio-ready component (`DialogUtils`) that finds and dismisses
native dialogs (message boxes, common dialogs) by button text or control ID,
via `BM_CLICK` — no cursor movement required, and it works even if the
dialog is behind other windows. It also fills dialogs in (text boxes, check boxes,
radio buttons, drop-downs, and Open/Save As file dialogs); those were verified with
the dialog in front, not behind other windows.

- Target frameworks: `net8.0-windows` / `net10.0-windows`
- Namespace: `DialogAutomation`
- Assembly: `DialogAutomation`

See the [Documentation](Documentation/README.md) folder for real-world usage
examples of every method.

This component implements its own minimal internal window/child-window
enumeration (the same `EnumWindows`/`EnumChildWindows` technique
WindowUtils uses) rather than referencing
the WindowUtils project — fully standalone, like every other component in
this repo.

## Enums

### `DialogButton`
A standard Windows MessageBox button, identified by its well-known control
ID, for use with `ClickDialogButtonById` (cast to `int`, e.g. `(int)DialogButton.Yes`):
`Ok`, `Cancel`, `Abort`, `Retry`, `Ignore`, `Yes`, `No`.

### `ControlCheckState`
The state of a check box or radio button, as reported by `TryGetControlCheckState`
(values are the Win32 `BST_*` constants): `Unchecked`, `Checked` (also the selected
radio button), `Indeterminate`.

## Constructors

| Constructor | Description |
|---|---|
| `DialogUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `DialogUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Types

### `DialogControlInfo`
Describes one control returned by `ListDialogControls`: `Handle` (`IntPtr`), `Id`
(`int`, the control ID used by `FindButtonById`), `Text` (`string`), `ClassName`
(`string`, the window class, e.g. `Button`/`Static`/`Edit`), `Enabled` (`bool`,
via `IsWindowEnabled` — a disabled `Button` silently ignores `BM_CLICK`), and
`IsPassword` (`bool`, true for an edit box with the password style, or a control that
says it shows a password character; its `Text` is always empty because
`ListDialogControls` never reads it, and `ToString()` prints `(password)` instead of a
value).

## Methods

### Find & Click

Examples and limits: [FindAndClick](Documentation/FindAndClick.md)

| Method | Signature | Description |
|---|---|---|
| `FindDialog` | `bool FindDialog(string titlePattern, out IntPtr hDialog, out bool canDismiss, bool exactMatch, int processId = 0)` | Finds a visible top-level dialog window by its title (exact or substring match, case-insensitive; optionally scoped to a process ID via `GetWindowThreadProcessId`) and reports whether it has a native `Button` control DialogUtils can click. Hidden windows are skipped, so it can't match a dialog before it actually appears. Returns the first match; use `FindAllDialogs` when more than one window could match. Returns True if found; never throws. |
| `FindAllDialogs` | `List<IntPtr> FindAllDialogs(string titlePattern, bool exactMatch = true, int processId = 0)` | Finds every visible top-level window whose title matches (exact or substring, case-insensitive; optionally process-scoped) — the same matching as `FindDialog`, but returning all matches instead of just the first. Returns an empty list if none match; never throws. |
| `CanDismissDialog` | `bool CanDismissDialog(IntPtr hDialog)` | Checks whether a dialog has at least one native `Button` control that `ClickButton`/`ClickDialogButtonById`/`ClickDialogButtonByText` can target. |
| `FindButtonByText` | `bool FindButtonByText(IntPtr hDialog, out IntPtr hButton, string buttonText, bool exactMatch = true)` | Finds a button on a dialog by its visible text (exact match, or substring when `exactMatch: false`). Returns True if found; never throws. |
| `FindButtonById` | `bool FindButtonById(IntPtr hDialog, out IntPtr hButton, int controlId)` | Finds a control on a dialog by its control ID, of any kind and not only buttons. Returns True if found; never throws. |
| `ClickButton` | `bool ClickButton(IntPtr hButton, int waitForEnabledMs = 500, int pollIntervalMs = 25)` | Invokes a button by sending it `BM_CLICK`, waiting briefly for the button and its dialog to become enabled first. Returns True if the click was sent; False if one stayed disabled, or the button moved to another window (then no click is sent). |
| `ClickDialogButtonById` | `bool ClickDialogButtonById(IntPtr hDialog, int controlId, out bool wasEnabled, int waitForEnabledMs = 500, int pollIntervalMs = 25)` | Invokes a button by its control ID — a well-known `DialogButton` value cast to `int`, or a custom ID from `ListDialogControls`. Returns True if the control was found; `wasEnabled` says if it was clicked. Never throws. |
| `ClickDialogButtonByText` | `bool ClickDialogButtonByText(IntPtr hDialog, string buttonText, out bool wasEnabled, out string message, bool exactMatch = true, int waitForEnabledMs = 500, int pollIntervalMs = 25)` | Finds a button by its visible text, reads it again, and invokes it once. Returns whether it was found; `wasEnabled` says if it was clicked. A check box, radio button or group box needs its whole text; a push button with the text goes first, a group box last. Never throws. |

### Read Text

Examples and limits: [ReadText](Documentation/ReadText.md#getdialogtext)

| Method | Signature | Description |
|---|---|---|
| `GetDialogText` | `string GetDialogText(IntPtr hDialog)` | Gets a dialog's message body (the first `Static`-class child control with non-empty text — skips icon controls, which have no text). |
| `GetControlText` | `string GetControlText(IntPtr hControl)` | Gets any control's text (buttons, labels, edit fields, drop-downs, title bars), including controls in another process. |

### Set Values

Examples and limits: [SetValues](Documentation/SetValues.md)

| Method | Signature | Description |
|---|---|---|
| `SetControlText` | `bool SetControlText(IntPtr hControl, string text, out string message)` | Sets a control's text (a text box, or the editable part of a drop-down) with `WM_SETTEXT` and reads it back to confirm (a standard password box of another program: only its length). The text is never included in a failure message. Never throws. |
| `TryGetControlCheckState` | `bool TryGetControlCheckState(IntPtr hControl, out ControlCheckState state, out string message)` | Reports whether a check box or radio button is checked. Never throws. |
| `SetControlChecked` | `bool SetControlChecked(IntPtr hControl, bool isChecked, out string message)` | Checks/unchecks a check box or selects a radio button, clicking only if needed, and confirms the result. Never throws. |
| `SelectComboItem` | `bool SelectComboItem(IntPtr hCombo, string itemText, out string message, bool exactMatch = true)` | Selects a drop-down item by its text (exact, or first containing) and notifies the dialog. When nothing matches, the message lists the first items. Never throws. |

### File Dialogs

Examples and limits: [FileDialogs](Documentation/FileDialogs.md)

| Method | Signature | Description |
|---|---|---|
| `SetFileDialogPath` | `bool SetFileDialogPath(IntPtr hDialog, string path, out string message)` | Types a path into an Open/Save As dialog's File name box without confirming it. Never throws. |
| `SelectFileDialogFileType` | `bool SelectFileDialogFileType(IntPtr hDialog, string fileTypeText, out string message, bool exactMatch = true)` | Chooses an entry in the dialog's file-type list (for example `CSV (*.csv)`, or `*.csv` with `exactMatch: false`). Never throws. |
| `SubmitFileDialog` | `bool SubmitFileDialog(IntPtr hDialog, string path, out string message, int closeTimeoutMs = 5000)` | Types the path, clicks Open/Save, and waits for the dialog to close. `false` with a message if it stays open (an overwrite confirmation or a file-not-found box). Never throws. |

### Discover & Highlight

Examples and limits: [ReadText](Documentation/ReadText.md#listdialogcontrols)

| Method | Signature | Description |
|---|---|---|
| `ListDialogControls` | `List<DialogControlInfo> ListDialogControls(IntPtr hDialog)` | Lists every control on a dialog (including nested controls) with its ID, text, and window class name. Password boxes are listed without their text (`IsPassword` is true). |
| `HighlightControl` | `bool HighlightControl(IntPtr hControl, Color color, int flashes = 3, int flashMs = 200, int lineWidth = 3)` | Flashes an inverting rectangle of the requested color around a control (e.g. a handle from `ListDialogControls`). Blocks the calling thread for roughly `(2 × flashes − 1) × flashMs` ms (about 1 second by default). Returns `false` above 60 seconds including pauses, above 100 pixels, or if flashing reaches the deadline. Never throws. |

### Wait-for-Dialog Polling

Examples and limits: [WaitForDialog](Documentation/WaitForDialog.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForDialog` | `bool WaitForDialog(string titlePattern, int timeoutMs, int pollIntervalMs, out IntPtr hWnd, bool exactMatch, int processId = 0)` | Polls for a visible top-level dialog matching the title (exact or substring, case-insensitive; optionally scoped to a process ID) until it appears or the timeout elapses. The required `exactMatch` value makes matching behavior explicit. |
| `WaitForDialogToClose` | `bool WaitForDialogToClose(IntPtr hWnd, int timeoutMs, int pollIntervalMs)` | Polls until a dialog handle is no longer valid, or the timeout elapses. |

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **The click methods only work against standard Win32 dialogs built from real
  `Button`/`Static`/`Edit` controls; owner-drawn or non-standard dialogs (some modern
  WPF/Electron/browser-rendered "dialogs" that are really just styled windows) may not respond
  to `BM_CLICK` at all — for those, use [KeyboardUtils](../keyboardutils/README.md) or
  MouseUtils's window-relative click methods instead. For
  popups inside a browser (JavaScript `alert`/`confirm`/`prompt` dialogs, in-page overlays)
  see [BrowserInterruptUtils](../browserinterruptutils/README.md).**
- **WinUI3/UWP app dialogs (e.g. the Windows 11 Notepad "Do you want to save changes?" prompt)
  have no `DialogUtils`-visible controls at all**: the prompt is a XAML `ContentDialog`
  composited inside the app's existing top-level window, not a separate dialog window, and its
  child HWNDs are all composition hosts. `FindDialog` still "finds" it (matching the app's
  window title), which is why `FindDialog`'s `out bool canDismiss` parameter and
  `CanDismissDialog` exist — check `canDismiss` before assuming a found window's buttons are
  clickable. When it's `false`, skip `DialogUtils` entirely and drive the dialog with
  [KeyboardUtils](../keyboardutils/README.md). See
  [A prompt that DialogUtils cannot dismiss](Documentation/FindAndClick.md#a-prompt-that-dialogutils-cannot-dismiss)
  for the keyboard example.
- **`FindDialog`/`WaitForDialog` only consider visible top-level windows**, so an app's hidden,
  pre-created windows whose titles already match (a common WinForms pattern) can't trigger a
  match before the dialog actually appears. They also accept an optional `processId` (resolved
  via `GetWindowThreadProcessId`) — pass the target app's process ID, e.g. from
  [WindowUtils](../windowutils/README.md)'s `GetWindowProcessId`/`FindWindowsByProcessId`, so a
  title that coincidentally appears in another app's window can never be matched or clicked.
- **Any program can show a window with the title that you look for.** `DialogUtils` cannot tell which one
  is real. Pass `processId` before you put a password or other private text in a dialog, or click a
  button that matters, and find the dialog directly before you use it. `SetControlText` writes to
  whatever window has the handle.
- **A `true` from a click does not prove a reaction.** A control that is not a button ignores the click.
  So does a program that runs as administrator when the automation does not. Both give `true`.
- **Dialog handles (`IntPtr`) become invalid once the dialog closes.** Re-find the dialog
  (or use `WaitForDialog`) rather than caching a handle across a long-running step.
- **Password boxes are not read by `ListDialogControls`.** Their `Text` is empty and `IsPassword`
  is true, so that a list of controls in a log has no password. A password field that the
  application or a browser draws itself cannot be recognized. See the limits of
  [`ListDialogControls`](Documentation/ReadText.md#listdialogcontrols) and of
  [`GetControlText`](Documentation/ReadText.md#getcontroltext).
- **Messages can hold text of the other program.** The message for "no such item" has the first 10
  items, each with at most 100 characters. Treat every `message` of this component as untrusted
  text: see [`SelectComboItem`](Documentation/SetValues.md#selectcomboitem) and
  [`SelectFileDialogFileType`](Documentation/FileDialogs.md#selectfiledialogfiletype).
- **Methods with their own limits.** Read them before you use the member:
  - Find & Click: [`FindDialog`](Documentation/FindAndClick.md#finddialog-findalldialogs), [`FindAllDialogs`](Documentation/FindAndClick.md#finddialog-findalldialogs), [`FindButtonByText`](Documentation/FindAndClick.md#findbuttonbytext), [`ClickButton`](Documentation/FindAndClick.md#clickbutton), [`ClickDialogButtonById`](Documentation/FindAndClick.md#clickdialogbuttonbyid), [`ClickDialogButtonByText`](Documentation/FindAndClick.md#clickdialogbuttonbytext)
  - Read Text: [`GetDialogText`](Documentation/ReadText.md#getdialogtext), [`GetControlText`](Documentation/ReadText.md#getcontroltext)
  - Set Values: [`SetControlText`](Documentation/SetValues.md#setcontroltext), [`TryGetControlCheckState`](Documentation/SetValues.md#trygetcontrolcheckstate), [`SetControlChecked`](Documentation/SetValues.md#setcontrolchecked), [`SelectComboItem`](Documentation/SetValues.md#selectcomboitem)
  - File Dialogs: [`SetFileDialogPath`](Documentation/FileDialogs.md#setfiledialogpath), [`SelectFileDialogFileType`](Documentation/FileDialogs.md#selectfiledialogfiletype), [`SubmitFileDialog`](Documentation/FileDialogs.md#submitfiledialog)
  - Discover & Highlight: [`ListDialogControls`](Documentation/ReadText.md#listdialogcontrols), [`HighlightControl`](Documentation/ReadText.md#highlightcontrol)
  - Wait-for-Dialog Polling: [`WaitForDialog`](Documentation/WaitForDialog.md#waitfordialog), [`WaitForDialogToClose`](Documentation/WaitForDialog.md#waitfordialogtoclose)
