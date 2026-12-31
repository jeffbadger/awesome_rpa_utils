# File Dialogs (Open / Save As)

[Find a method](../../../CrossReference.md#dialogutils-file-dialogs) · [Exact signatures](../README.md#file-dialogs) · [All pages](README.md)

Upload and download flows end at an Open or Save As dialog. `SubmitFileDialog` does the whole job in
one call; `SetFileDialogPath` and `SelectFileDialogFileType` are the pieces when you need control over
the steps.

**For every method on this page**

- The methods return `bool` with an `out string message` explaining why on failure, and none of them
  throw. They work on a dialog in another application.
- **The path goes into the File name box unchanged.** If a part of it comes from outside data, check it
  first. Quotes choose several files, and `..\`, a full path or a network path (`\\server\...`) goes to
  another folder or computer.
- **The File name box and the file-type list are found structurally**, not by control ID: see
  [How the File name box is found](#how-the-file-name-box-is-found).

**On this page:** [SetFileDialogPath](#setfiledialogpath) · [SelectFileDialogFileType](#selectfiledialogfiletype) · [SubmitFileDialog](#submitfiledialog) · [When the dialog stays open](#when-the-dialog-stays-open) · [How the File name box is found](#how-the-file-name-box-is-found)

## SetFileDialogPath

Types a path into an Open/Save As dialog's File name box, without confirming the dialog.

**In:** hDialog, path

**Out:** –

**Example.** Use it when something must happen between typing and confirming, or when the confirming
click is a different button:

```csharp
dialog.SetFileDialogPath(hDialog, @"C:\Inbox\statement.pdf", out _);
// ...
dialog.ClickDialogButtonById(hDialog, (int)DialogButton.Ok, out _);   // Open/Save is always control ID 1
```

A dialog that allows several selections takes each name in quotes, separated by spaces:

```csharp
dialog.SetFileDialogPath(hDialog, "\"a.pdf\" \"b.pdf\" \"c.pdf\"", out _);
```

**Limits**

- A dialog that does not look like an Open/Save dialog — one with no folder view — is refused, instead
  of typing into its first edit box (a Font dialog's font-name box, for example). If a dialog is not
  recognized, inspect it with [`ListDialogControls`](ReadText.md#listdialogcontrols) and use
  [`SetControlText`](SetValues.md#setcontroltext) with the right handle: see
  [How the File name box is found](#how-the-file-name-box-is-found).
- The result is confirmed by reading the File name box back: `true` means the box holds the path now.
- **The path goes into the box unchanged.** If a part of it comes from outside data, check it first:
  quotes choose several files, and `..\`, a full path or a network path (`\\server\...`) goes to
  another folder, or to another computer.

## SelectFileDialogFileType

Chooses an entry in an Open/Save As dialog's file-type list ("Save as type" / "Files of type"), and
tells the dialog.

**In:** hDialog, fileTypeText [exactMatch = true]

**Out:** –

**Example.** A Save As dialog gives a name typed *without* an extension the extension of the selected
type, so pick the type before submitting:

```csharp
dialog.SelectFileDialogFileType(hDialog, "*.csv", out _, exactMatch: false);   // first type containing "*.csv"
dialog.SubmitFileDialog(hDialog, @"C:\Reports\claims", out _);                 // saved as claims.csv
```

`exactMatch: true` (the default) needs the entry's whole text, such as
`CSV (*.csv)`; `exactMatch: false` chooses the first entry that contains the text,
ignoring case. If nothing matches, the message lists the entries that are there:

```text
The combo box has no item matching 'Nonexistent'. Items: 'Text (*.txt)', 'CSV (*.csv)', 'All files (*.*)'.
```

**Limits**

- A dialog without a recognizable file-type list is refused. Then find the combo box with
  [`ListDialogControls`](ReadText.md#listdialogcontrols) and use
  [`SelectComboItem`](SetValues.md#selectcomboitem) with its handle.
- **The message for "no such entry" lists the entries of the dialog**: text of the other program in a
  message that can end up in a log. See [`SelectComboItem`](SetValues.md#selectcomboitem), which this
  method uses inside — its limits for long lists apply too.

## SubmitFileDialog

Types the path, clicks the dialog's Open/Save button, and waits for the dialog to close.

**In:** hDialog, path [closeTimeoutMs = 5000]

**Out:** –

**Example.** "Save As" appeared after the automation clicked Save in the target app:

```csharp
// "Save As" appeared, confirmed with WaitForDialog:
dialog.WaitForDialog("Save As", 10000, 100, out IntPtr hDialog, exactMatch: true);

if (!dialog.SubmitFileDialog(hDialog, @"C:\Reports\claims-2026-09.csv", out string message))
{
    Logger.Warn($"Save As did not complete: {message}");
}
```

A full path also changes the dialog's folder, so there is no need to navigate first. It waits for the
dialog to close for 5 seconds by default; pass `closeTimeoutMs` for a slower network path, up to 5
minutes.

**Limits**

- **`true` means that the dialog closed after Open/Save was clicked — not that a file was saved.** It
  does not prove that the file exists or was written, and a dialog closed with Cancel would look the
  same: the method only ever clicks Open/Save (control ID 1).
- **`false` usually means the dialog is still open behind a second message box** — an overwrite
  confirmation or a file-not-found box; answer it, then continue. See
  [When the dialog stays open](#when-the-dialog-stays-open).
- Directly before the click it reads the File name box again, and does not click if another name is
  there.
- `closeTimeoutMs` is 0 to 300,000 (5 minutes); a value outside that gives `false` with a message.
- A dialog with no Open/Save button (control ID 1) returns `false` after typing the path.
- **The path goes into the box unchanged.** If a part of it comes from outside data, check it first:
  quotes choose several files, and `..\`, a full path or a network path (`\\server\...`) goes to
  another folder, or to another computer.

## When the dialog stays open

Windows sometimes keeps the dialog open after Open/Save is clicked, with a second message box in
front of it:

- **Save As over an existing file** asks *"... already exists. Do you want to replace it?"*
- **Open of a file that does not exist** reports that it cannot be found.

Either way `SubmitFileDialog` returns `false` and the message says the dialog is still open. Answer
the message box by its **button text**:

```csharp
if (!dialog.SubmitFileDialog(hDialog, path, out string message, closeTimeoutMs: 2000))
{
    // Overwrite prompt? It is a separate window in the same process.
    if (dialog.WaitForDialog("Confirm Save As", 3000, 50, out IntPtr hConfirm, exactMatch: true))
    {
        dialog.ClickDialogButtonByText(hConfirm, "Yes", out _, out _);   // replace the file
        dialog.WaitForDialogToClose(hDialog, 5000, 50);
    }
}
```

Use `ClickDialogButtonByText`, not `ClickDialogButtonById(...DialogButton.Yes)`: these boxes are laid
out by DirectUI and every button in them has control ID 0, so an ID lookup finds nothing. Their
titles and button text are also in the language of the operating system, so a non-English machine
needs the localized words. Their message text is drawn by DirectUI too, so `GetDialogText` reads it
as empty.

For an error box, click its `OK` the same way, then either correct the path or click the file dialog's
Cancel (`ClickDialogButtonById(hDialog, (int)DialogButton.Cancel, ...)` does work on the file dialog
itself).

## How the File name box is found

The File name box has one control ID in some dialogs and no ID at all (it sits inside a DirectUI host)
in others, and every Open/Save dialog also contains an Explorer address bar and a search box, which
are edit boxes too. So it is found by structure, and the address bar and search box are skipped.

These methods refuse a dialog that does not look like an Open/Save dialog - one with no folder view -
rather than type into whatever edit box comes first. A Font dialog, for instance, has combo boxes with
edit boxes in them, and a path typed into its font-name box would be a silent misfire. If your dialog
is not recognized, inspect it and drive it by handle:

```csharp
foreach (var c in dialog.ListDialogControls(hDialog))
    Console.WriteLine($"0x{c.Handle.ToInt64():X}  id={c.Id}  {c.ClassName}  '{c.Text}'");

dialog.SetControlText(editHandle, @"C:\file.txt", out _);   // see Set Values
```

Not tested: folder pickers (Browse For Folder). Not reachable: the Windows 11 Notepad-style XAML
dialogs, which have no controls of their own for `DialogUtils` to reach - see
[A prompt that DialogUtils cannot dismiss](FindAndClick.md#a-prompt-that-dialogutils-cannot-dismiss).
