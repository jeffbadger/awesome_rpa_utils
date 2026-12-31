# Wait for Dialog

[Find a method](../../../CrossReference.md#dialogutils-wait-for-dialog-polling) · [Exact signatures](../README.md#wait-for-dialog-polling) · [All pages](README.md)

Wait for a dialog to appear, or to close: the two look again and again, so an automation can hold a
step until Windows shows or removes a window.

**For every method on this page**

- The methods never throw and have no `message`: `false` means "the time is over", as each limit says.
- Only visible top-level windows count, so an app's hidden, pre-created windows whose titles already
  match cannot trigger a match before the dialog actually appears.
- **Any program can show a window with the title that you look for.** Pass `processId` below before
  you put a password or other private text in a dialog, or click a button that matters.
- A `pollIntervalMs` below 1 counts as 1, and the method can return about one `pollIntervalMs` after
  the time is over.
- With a `timeoutMs` of 0 or less the method looks one time.

**On this page:** [WaitForDialog](#waitfordialog) · [WaitForDialogToClose](#waitfordialogtoclose)

## WaitForDialog

Looks again and again for a visible top-level dialog whose title matches, until the dialog appears or
`timeoutMs` is over. `exactMatch` is required, so the matching behavior is explicit at every call.

**In:** titlePattern, timeoutMs, pollIntervalMs, exactMatch, [processId = 0]

**Out:** hWnd, returns `true` when it appeared in time, **no message**

**Example.** Wait for a save-confirmation dialog that may or may not appear:

```csharp
if (dialog.WaitForDialog("Save changes", timeoutMs: 3000, pollIntervalMs: 100,
                         out IntPtr hWnd, exactMatch: false))
{
    dialog.ClickDialogButtonById(hWnd, (int)DialogButton.No, out _);
}
// else: the app closed without prompting - nothing to do
```

Scope the wait to the target application, so another app's window with a coincidentally similar title
can never trigger the automation. Get the process ID from
[WindowUtils](../../windowutils/README.md) (`GetWindowProcessId` / `FindWindowsByProcessId`):

```csharp
int targetPid = windows.GetWindowProcessId(appMainWindow);
if (dialog.WaitForDialog("Confirm", timeoutMs: 5000, pollIntervalMs: 100,
                         out IntPtr hWnd, exactMatch: false, processId: targetPid))
{
    dialog.ClickDialogButtonById(hWnd, (int)DialogButton.Yes, out _);
}
```

Pass `exactMatch: true` when the title must match exactly — a dialog titled "Confirm" should not match
a window titled "Confirm changes":

```csharp
if (dialog.WaitForDialog("Confirm", timeoutMs: 5000, pollIntervalMs: 100,
                         out IntPtr hWnd, exactMatch: true))
{
    dialog.ClickDialogButtonById(hWnd, (int)DialogButton.Yes, out _);
}
```

**Limits**

- `false` when no dialog appeared in time; `hWnd` is then `IntPtr.Zero`.
- It gives the **first** matching window. When more than one window could match (e.g. two apps both
  showing a "Confirm" dialog), use [`FindAllDialogs`](FindAndClick.md#finddialog-findalldialogs) to
  get every match, or scope with `processId`.
- **Any program can show a window with the title that you look for**: the method cannot tell which one
  is real, and cannot tell what the window belongs to. It would receive the password or the click that
  you intend for the real dialog. Pass `processId`, and read the rules at the top of this page before
  you act on what it finds.
- Matching is case-insensitive; `exactMatch: false` matches any title that contains the text. A null
  or empty `titlePattern` never matches.
- Titles are read with `GetWindowText`, which sends no message to the other program: polling can never
  stall on an unresponsive application. See also the limits of
  [`FindDialog`](FindAndClick.md#finddialog-findalldialogs).

## WaitForDialogToClose

Looks again and again until a dialog handle is no longer valid — the dialog closed — or `timeoutMs`
is over.

**In:** hWnd, timeoutMs, pollIntervalMs

**Out:** returns `true` when the dialog closed in time, **no message**

**Example.** After clicking the button that should close the dialog:

```csharp
dialog.ClickDialogButtonById(hWnd, (int)DialogButton.Ok, out _);
dialog.WaitForDialogToClose(hWnd, timeoutMs: 5000, pollIntervalMs: 100);
```

`ClickDialogButtonByText` cannot report whether the application acted on the click; when the
disappearance of the original dialog handle is the outcome the automation needs to observe, call this
after it:

```csharp
if (dialog.ClickDialogButtonByText(hWnd, "Yes", out bool wasEnabled, out _) && wasEnabled)
{
    bool closed = dialog.WaitForDialogToClose(hWnd, 5000, 100);
    // This confirms only that the original dialog handle disappeared.
}
```

**Limits**

- **It confirms only that the window is gone**, not that the click was accepted or that the file was
  saved.
- **`true` comes as soon as the handle is invalid**: also at once, when the dialog was already closed
  before the call. `false` means it was still there when the time was over; it does not say why.
- Dialog handles become invalid once the dialog closes: re-find the dialog (or use
  [`WaitForDialog`](#waitfordialog)) rather than caching a handle across a long-running step.
