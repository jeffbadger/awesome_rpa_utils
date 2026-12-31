# Read Text

[Find a method](../../../CrossReference.md#dialogutils-read-text) · [Exact signatures](../README.md#read-text) · [All pages](README.md)

Read a dialog's message body or any control's text, list a dialog's controls, and flash a rectangle
around one to confirm which on-screen control a handle belongs to. This page also holds the group
**Discover & Highlight** (`ListDialogControls`, `HighlightControl`).

**For every method on this page**

- The methods never throw and have no `message`.
- **Reading other applications.** `GetControlText` asks the control directly (`WM_GETTEXT`): that is
  how the edit boxes and drop-downs of another application can be read at all — `GetWindowText`
  deliberately returns an empty string for those. The request has a time-out that gives up at once on
  a hung application.
- **A control list is the kind of thing that ends up in a log.** Password boxes are never read for it:
  see the limits of [`ListDialogControls`](#listdialogcontrols).

**On this page:** [GetDialogText](#getdialogtext) · [GetControlText](#getcontroltext) · [ListDialogControls](#listdialogcontrols) · [HighlightControl](#highlightcontrol)

## GetDialogText

Gets a dialog's message body: the text of the first `Static`-class child control that has text.

**In:** hDialog

**Out:** returns the message text, or empty, **no message**

**Example.** Log an error message before dismissing it:

```csharp
string message = dialog.GetDialogText(hWnd);
Console.WriteLine($"Dialog said: {message}");
dialog.ClickDialogButtonById(hWnd, (int)DialogButton.Ok, out _);
```

**Limits**

- `Static` children with empty text are skipped, such as an icon control on a MessageBox with an icon
  set, so the message body is found wherever the icon control appears among the children.
- An empty string also comes back when the message is not drawn as text of a `Static` control: the
  message boxes over the Open/Save dialogs are drawn by DirectUI and read as empty. See
  [When the dialog stays open](FileDialogs.md#when-the-dialog-stays-open).
- Reading gives up after 30 seconds on a dialog that answers slowly, and the result is empty.
- On a zero handle the result is empty: it no longer walks every top-level window of the desktop.

## GetControlText

Gets any control's text — button labels, static labels, edit fields, drop-downs, and the dialog's own
title bar — including controls in another process.

**In:** hControl

**Out:** returns the text of the control, **no message**

**Example.** Confirm what a file dialog's File name box holds before confirming it, and which entry a
drop-down currently shows:

```csharp
string typed = dialog.GetControlText(fileNameEditHandle);
string fileType = dialog.GetControlText(fileTypeComboHandle);   // e.g. "CSV (*.csv)"
```

The dialog's title bar text is the text of the dialog handle itself:

```csharp
string title = dialog.GetControlText(hWnd);
```

**Limits**

- At most 1,048,576 characters of one control are read.
- For an invalid handle, and for a control that does not answer the text request, the method falls
  back to the window caption (`GetWindowText`), which is not what the control holds: it can be empty,
  or an old window title.
- **What comes back for a password box depends on whose process holds it.** For the standard class
  `Edit` of **another** program, Windows keeps the contents: the method gives the text that the box
  was made with, usually empty. For a box with another class name, and for a password box of the
  robot's own process, the method returns the real password from the handle you give it: do not log
  the result.

## ListDialogControls

Lists every control on a dialog — including controls nested inside another control, such as inside a
host window — with its handle, control ID, text, window class, whether it is enabled, and whether it
holds a password.

**In:** hDialog

**Out:** returns one `DialogControlInfo` for each control, **no message**

**Example.** Run this once against a target dialog and inspect the output:

```csharp
foreach (var control in dialog.ListDialogControls(hWnd))
{
    Console.WriteLine(control);   // [1001] Edit: "C:\file.txt"   or   [1002] Edit: (password)
}
```

Pairs well with [`HighlightControl`](#highlightcontrol) to confirm which on-screen control a handle
belongs to, and with [`ClickDialogButtonById`](FindAndClick.md#clickdialogbuttonbyid), which takes an
ID from the list directly.

**Limits**

- **Password boxes are never read.** The `Text` of a password edit box is empty and `IsPassword` is
  `true`, so that a list of controls in a log has no password. An edit box with the password style is
  recognized by its class. Each other control that is not a known button, label or list, such as
  Delphi's `TEdit` or a rich edit box, is asked if it shows a password character; if it does not
  answer, its `Text` is empty and `IsPassword` is `false`. A password field that the application or a
  browser draws itself **cannot be recognized**. Look at the list before you keep it in a log: other
  boxes can hold private text too.
- On a dialog that answers slowly, or that holds more than 16,777,216 characters of text in all,
  reading stops after 30 seconds: the other controls are still listed, but their `Text` is empty.
- A zero handle gives an empty list: it no longer walks every top-level window of the desktop.

## HighlightControl

Flashes an inverting rectangle of a color around a control to visually confirm which on-screen
control a handle corresponds to.

**In:** hControl, color [flashes = 3] [flashMs = 200] [lineWidth = 3]

**Out:** returns `true` when it was highlighted, **no message**

**Example.**

```csharp
var controls = dialog.ListDialogControls(hWnd);
dialog.HighlightControl(controls[2].Handle, System.Drawing.Color.Red);
```

**Limits**

- **It blocks the calling thread** for roughly `(2 × flashes − 1) × flashMs` milliseconds, including
  the pauses between flashes: about 1 second with the defaults.
- **Limits for a highlight.** It returns `false` before drawing if the schedule exceeds 60 seconds
  including pauses or `lineWidth` exceeds 100 pixels. It also returns `false` if flashing reaches the
  deadline. Drawing and Windows timing can cause a schedule close to 60 seconds to reach it. A
  `flashes`, `flashMs` or `lineWidth` below 1 counts as 1.
- The rectangle is drawn with an erase-exactly XOR pen: drawing it twice erases it, and no permanent
  pixels are left behind — but if the control repaints while the rectangle is visible, the second
  pass may not fully erase it, and the apparent color varies with what is underneath. Nothing is
  drawn over an exclusive fullscreen (DirectX) application.
- Under DPI virtualization (a process that isn't DPI-aware on a scaled display), the rectangle can be
  drawn offset from the control.
- `false` also for an invalid handle, or when a draw fails.
