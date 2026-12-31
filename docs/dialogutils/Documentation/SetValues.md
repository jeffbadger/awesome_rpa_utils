# Set Values

[Find a method](../../../CrossReference.md#dialogutils-set-values) · [Exact signatures](../README.md#set-values) · [All pages](README.md)

Filling in a dialog: typing into a text box, ticking a check box, choosing a radio button, picking an
item from a drop-down.

**For every method on this page**

- The methods return `bool` with an `out string message` that explains why on failure, and none of
  them throw.
- **They confirm by reading the control back**, so a `true` means the control is now in the requested
  state, not just that a message was sent. The one exception is a standard password box of another
  program: see [SetControlText](#setcontroltext).
- When Windows denies access (error 5), the method returns `false` and `message` explains that the
  other program may run as administrator.
- You need a **control handle**, which you get from
  [`ListDialogControls`](ReadText.md#listdialogcontrols), [`FindButtonById`](FindAndClick.md#findbuttonbyid)
  or [`FindButtonByText`](FindAndClick.md#findbuttonbytext).

**On this page:** [SetControlText](#setcontroltext) · [TryGetControlCheckState](#trygetcontrolcheckstate) · [SetControlChecked](#setcontrolchecked) · [SelectComboItem](#selectcomboitem) · [Finding the handle you need](#finding-the-handle-you-need)

## SetControlText

Sets a control's text — a text box, or the editable part of a drop-down — and reads it back to
confirm it took.

**In:** hControl, text

**Out:** –

**Example.** A legacy app pops up a "Connect to server" dialog asking for a host name:

```csharp
var controls = dialog.ListDialogControls(hDialog);
var hostBox = controls.First(c => c.ClassName == "Edit");

if (!dialog.SetControlText(hostBox.Handle, "claims-prod-02", out string message))
{
    Logger.Error($"Could not fill in the host name: {message}");
}
dialog.ClickDialogButtonById(hDialog, (int)DialogButton.Ok, out _);
```

**Limits**

- **Sensitive text is never echoed.** A failure message describes what went wrong, but never includes
  the text that was being set, so a password typed into a login dialog does not end up in a log.
- **For a standard password box (class `Edit`) of another program, only the length is checked.**
  Windows does not let its text be read back. The method then returns `true` when the box accepted the
  text and reports the same length. **The text itself was not checked:** a box that changes characters
  and keeps the length also gives `true` — confirm the dialog and check the result in the application.
  A password box of this program returns `false` unless the text is really there.
- **`SetControlText` writes to whatever window has the handle.** Any program can show a window with
  the title that you look for. Get the handle from a dialog of the right program (`processId` of
  [`FindDialog`](FindAndClick.md#finddialog-findalldialogs)), and find it directly before you set a
  password or other private text.
- It writes the text directly, as if typed and committed, but most applications only read the box when
  the dialog is confirmed — confirm it (above) rather than expecting the app to react as you type.
  An empty string clears the box; `null` is refused.
- A read-only text box is refused up front and left unchanged (`WM_SETTEXT` would otherwise write
  straight past the read-only style). If the text does not stick — the box is length-limited, or
  reformats what it is given — the result is `false` and says so.
- When Windows denies access (error 5), the result is `false`, and `message` says that the other
  program may run as administrator.

## TryGetControlCheckState

Reports whether a check box or radio button is checked.

**In:** hControl

**Out:** state

**Example.** Look without changing anything:

```csharp
if (dialog.TryGetControlCheckState(includeHeaders, out ControlCheckState state, out string message)
    && state == ControlCheckState.Checked)
{
    // already on
}
```

`ControlCheckState` is `Unchecked`, `Checked` (also the selected radio button), or `Indeterminate` (the
third state of a three-state check box).

**Limits**

- Only a check box, radio button or three-state box of the class `Button` — or a WinForms control of
  the button family that is not owner-drawn — has a check state. A push button, group box, or control
  of another kind gives `false` with a message.
- **Controls that the application draws itself are refused**, as WinForms check boxes are: there is no
  Win32 state to read. The message points at [UIAutomationUtils](../../uiautomationutils/README.md)
  (`IsToggled`/`Toggle`), which is the right tool for them — the same refusal as in
  [`SetControlChecked`](#setcontrolchecked).
- It reads the state without clicking.
- When Windows denies access (error 5), the result is `false`, and `message` says that the other
  program may run as administrator.

## SetControlChecked

Checks or unchecks a check box, or selects a radio button, by clicking it only when a change is
needed, and confirms the result.

**In:** hControl, isChecked

**Out:** –

**Example.** A print or export dialog has an "Include headers" check box that must be on, and an
orientation choice that must be Landscape:

```csharp
dialog.SetControlChecked(includeHeaders, true, out _);    // clicks only if it is not already checked
dialog.SetControlChecked(landscape, true, out _);         // selects the radio button
```

It is safe to call whatever the current state is: it reads the state first and clicks only if a change
is needed.

**Limits**

- **It clicks (`BM_CLICK`) rather than setting the state directly.** The application's own click
  handling runs and it finds out — setting the state directly would change the box on screen without
  telling the app, which then behaves as if nothing changed.
- **A radio button cannot be unchecked.** Select another button in its group;
  `SetControlChecked(radio, false, ...)` on a selected radio button returns `false` with a message
  saying so. On one that is already off it simply succeeds. A three-state check box may take two
  clicks.
- A control or dialog that is disabled cannot be clicked: the result is `false`.
- Applications that draw their own check boxes and radio buttons — WinForms does — have no Win32
  state: the method refuses them with a message pointing at
  [UIAutomationUtils](../../uiautomationutils/README.md) (`IsToggled`/`Toggle`), the same refusal as
  in [`TryGetControlCheckState`](#trygetcontrolcheckstate). The same is true of any button that is not
  a check box or radio button.
- After the click the state is read back, and a click that does not leave the requested state returns
  `false`.
- When Windows denies access (error 5), the result is `false`, and `message` says that the other
  program may run as administrator.

## SelectComboItem

Selects a drop-down item by its text, and tells the dialog that the selection changed.

**In:** hCombo, itemText [exactMatch = true]

**Out:** –

**Example.** A Font dialog's style must be Bold:

```csharp
dialog.FindButtonById(hDialog, out IntPtr styleList, 1137);
if (!dialog.SelectComboItem(styleList, "Bold", out string message))
{
    Logger.Warn(message);   // lists the items that are actually there
}
```

**Limits**

- **It tells the dialog that the selection changed**: it sends `CBN_SELCHANGE` and then
  `CBN_SELENDOK` to the parent. Both matter: ordinary dialogs and WinForms react to the first, but the
  Open/Save dialogs act only on the second and ignore a lone `CBN_SELCHANGE` — their file-type filter
  would stay as it was.
- **Before it tells the dialog, it reads the chosen item again**: if the list changed during the
  selection, it returns `false` and tells the dialog nothing. Another item can then be selected, so
  call it again before you confirm the dialog.
- **Limits for a list that answers slowly or is very long.** At most 100,000 items, 1,048,576
  characters for one item (a longer one counts as empty), and 30 seconds and 16,777,216 characters for
  the whole list. Above a limit it selects nothing and returns `false` with a message.
- **Messages can hold text of the other program.** The message for "no such item" lists the first 10
  items, each with at most 100 characters.
- The result is read back: it returns `false` when the selection did not stay on the requested item,
  and when the dialog did not receive the selection notification.
- The handle must be a combo box: for a `ComboBoxEx32` (the address-bar style drop-down), pass the
  `ComboBox` inside it.
- Items are matched by the text the list stores; a list that draws its own items without storing text
  cannot be matched. `exactMatch: false` chooses the first item that *contains* the text. It is safe to
  call when the item is already selected.
- When Windows denies access (error 5), the result is `false`, and `message` says that the other
  program may run as administrator.

## Finding the handle you need

```csharp
foreach (var c in dialog.ListDialogControls(hDialog))
    Console.WriteLine($"id={c.Id,5}  {c.ClassName,-16}  '{c.Text}'");
```

`FindButtonById` finds a direct child by control ID (despite the name it is not limited to buttons).
Controls inside a host window — as in a Save As dialog — are only reached through
`ListDialogControls`, which lists nested controls too.
