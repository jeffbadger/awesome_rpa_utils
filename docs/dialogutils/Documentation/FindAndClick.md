# Find & Click

[Find a method](../../../CrossReference.md#dialogutils-find--click) · [Exact signatures](../README.md#find--click) · [All pages](README.md)

Find a dialog by its title, and invoke its buttons by handle, control ID or text.

**For every method on this page**

- The methods never throw and have no `message` — except
  [`ClickDialogButtonByText`](#clickdialogbuttonbytext), which has one: `false` then means "not found"
  or "nothing was clicked", as each limit says.
- Handles are only valid while the window is there: find the dialog again in a later step.
- **Any program can show a window with the title that you look for.** `DialogUtils` cannot tell which
  one is real. Pass `processId` where the method has it, before you put a password or other private
  text in a dialog, or click a button that matters.

**On this page:** [FindDialog, FindAllDialogs](#finddialog-findalldialogs) · [CanDismissDialog](#candismissdialog) · [FindButtonByText](#findbuttonbytext) · [FindButtonById](#findbuttonbyid) · [ClickButton](#clickbutton) · [ClickDialogButtonById](#clickdialogbuttonbyid) · [ClickDialogButtonByText](#clickdialogbuttonbytext) · [A prompt that DialogUtils cannot dismiss](#a-prompt-that-dialogutils-cannot-dismiss)

## FindDialog, FindAllDialogs

- `FindDialog`: Finds the first visible top-level dialog whose title matches, and says whether it has
  a native `Button` control that the click methods can target.
- `FindAllDialogs`: Finds every visible top-level dialog whose title matches — the same matching, but
  all matches instead of the first.

**In:** titlePattern, exactMatch, [processId = 0] (`exactMatch` has no default in `FindDialog`, so every
call says how to match)

**Out:** of `FindDialog`: hDialog, canDismiss. Of `FindAllDialogs`: the handles, as a list.

**Example.** The automation waits nothing here: it looks once at what is open now, and only clicks a
dialog of its own application.

```csharp
if (dialog.FindDialog("Confirm", out IntPtr hWnd, out bool canDismiss,
                      exactMatch: false, processId: targetPid))
{
    if (canDismiss)
        dialog.ClickDialogButtonById(hWnd, (int)DialogButton.Yes, out _);
    else
        keyboard.PressKey(VirtualKey.Enter, out _);   // see A prompt that DialogUtils cannot dismiss, below
}
```

When more than one window could match, take them all and pick:

```csharp
List<IntPtr> matches = dialog.FindAllDialogs("Confirm", exactMatch: false, processId: targetPid);
if (matches.Count > 0)
{
    // Pick the one you want (e.g. the topmost, or the one whose controls you recognize),
    // then drive it as usual:
    dialog.ClickDialogButtonById(matches[0], (int)DialogButton.Yes, out _);
}
```

**Limits**

- Only **visible** top-level windows count. An app's hidden, pre-created windows whose titles already
  match (a common WinForms pattern) cannot match before the dialog actually appears.
- `FindDialog`: returns the **first** matching window. When two programs could both show such a
  dialog, use `FindAllDialogs` to get every match, or scope with `processId`.
- **Any program can show a window with the title that you look for.** Get `processId` from
  [WindowUtils](../../windowutils/README.md)'s `GetWindowProcessId`/`FindWindowsByProcessId`, and
  find the dialog again directly before you click a button that matters.
- Matching is case-insensitive; `exactMatch: false` matches any title that contains the text.
- Titles are read with `GetWindowText`, which sends no message to the other program: scanning the
  desktop can never stall on an unresponsive application.
- The search walks the top-level windows each call: a few milliseconds on a desktop with many open
  windows.
- A null or empty `titlePattern` never matches.
- `FindDialog`: **a modern WinUI3/UWP prompt is not a dialog of its own.** The prompt reuses the app's
  top-level window, so `FindDialog` finds it, but it has no `Button` controls and `canDismiss` is
  `false`. See
  [A prompt that DialogUtils cannot dismiss](#a-prompt-that-dialogutils-cannot-dismiss).

## CanDismissDialog

Tells whether a dialog has at least one child control of the class `Button` that the click methods
can target.

**In:** hDialog

**Out:** returns `true` when there is one, **no message**

**Example.** For a handle that you already have, for example from [`WaitForDialog`](WaitForDialog.md#waitfordialog):

```csharp
dialog.WaitForDialog("Save changes", 3000, 100, out IntPtr hWnd, exactMatch: false);
if (dialog.CanDismissDialog(hWnd))
{
    dialog.ClickDialogButtonById(hWnd, (int)DialogButton.No, out _);
}
else
{
    keyboard.PressKey(VirtualKey.Escape, out _);   // drive the prompt with the keyboard instead
}
```

A child with the class `Button` counts, also a check box or radio button. `false` also comes for the
modern WinUI3/UWP prompts that the application draws itself: see
[A prompt that DialogUtils cannot dismiss](#a-prompt-that-dialogutils-cannot-dismiss). This is the
standalone check behind `FindDialog`'s `canDismiss`.

## FindButtonByText

Finds a control of the class `Button` on a dialog by its visible text, ignoring case and the `&`
access-key mnemonic.

**In:** hDialog, buttonText [exactMatch = true]

**Out:** hButton, returns `true` when found, **no message**

**Example.** The lower-level way to click: find the button, then click it by handle.

```csharp
if (dialog.FindButtonByText(hWnd, out IntPtr okButton, "OK"))
{
    dialog.ClickButton(okButton);
}
```

`ClickButton` knows only the handle. If the button gets another text after you found it, it is clicked
all the same. [`ClickDialogButtonByText`](#clickdialogbuttonbytext) reads the text again directly
before the click, so use that when the text matters.

**Limits**

- The `&` access-key mnemonic is stripped from the button's text and from yours before comparing: a
  standard `MessageBox`'s Yes button is literally `"&Yes"` in the window text — Windows only *draws*
  the `&` as an underline — so matching plain `"Yes"` finds it. A literal `&` in a label (written
  `&&`) is compared as one `&`.
- Check boxes, radio buttons and group boxes have the class `Button` too. They are found as well, also
  by a part of their text, and the first match is given. Give the whole text, or use
  [`FindButtonById`](#findbuttonbyid), when a part could match several.
- A button that counts down (`OK (3)`, `OK (2)`) works by handle, by ID, and by a part of its text.
- WinForms controls that draw themselves have another class name, and are not found by text.
- `buttonText` empty or null gives `false`.
- On a dialog that answers slowly, the search stops after 30 seconds, as if there was no match.
- Every call walks the child controls of the dialog again: a linear scan of a few milliseconds, not a
  concern for interactive automation use.
- A zero handle gives `false`: it no longer walks every top-level window of the desktop.

## FindButtonById

Finds a direct child of a dialog by its control ID.

**In:** hDialog, controlId

**Out:** hButton, returns `true` when found, **no message**

**Example.**

```csharp
if (dialog.FindButtonById(hWnd, out IntPtr detailsButton, 1001))
{
    dialog.HighlightControl(detailsButton, System.Drawing.Color.Red);
}
```

**Finds any control with this ID, not only buttons:** an edit box, a drop-down, a label. Note the name
is from the days when buttons were all it was used for. Use
[`ListDialogControls`](ReadText.md#listdialogcontrols) to see which IDs a dialog has.

## ClickButton

Invokes a button by sending it `BM_CLICK` — no cursor movement, and it works even if the dialog is
behind other windows — after waiting briefly for the button and its dialog to become enabled.

**In:** hButton [waitForEnabledMs = 500] [pollIntervalMs = 25]

**Out:** returns `true` when the click was sent, **no message**

**Example.**

```csharp
if (dialog.FindButtonByText(hWnd, out IntPtr okButton, "OK"))
{
    dialog.ClickButton(okButton);
}
```

A dialog can be slow to become interactive, and a click on a disabled button is silently ignored by
Windows. By default the method waits up to 500 ms for the button and its dialog to become enabled:

```csharp
// Wait longer for a dialog known to be slow to become interactive:
dialog.ClickButton(okButton, waitForEnabledMs: 2000);

// Or look only once, without waiting:
dialog.ClickButton(okButton, waitForEnabledMs: 0);
```

**Limits**

- **`true` means that the click was sent, not that the program reacted.** Windows gives no reliable
  sign that an application acted on `BM_CLICK`. A control that is not a button ignores the click, so
  does a program that runs as administrator when the automation does not, and a click handler can
  ignore the click for reasons that are not visible through Win32 at all (app-internal validation or
  state that `IsWindowEnabled` does not reflect). All give `true`. Check the result in the
  application, for example with [`WaitForDialogToClose`](WaitForDialog.md#waitfordialogtoclose).
- **`false` means that no click was sent:** the button or its dialog was still disabled after
  `waitForEnabledMs`, its window was gone, or it moved to another top-level window during the wait.
  A dialog is disabled while it waits for its own second dialog; its buttons still read as enabled,
  so click the buttons of that one first. A disabled panel between a button and its dialog is not
  seen.
- **It works only against standard Win32 dialogs built from real `Button`/`Static`/`Edit` controls.**
  Owner-drawn or non-standard dialogs (some modern WPF/Electron/browser-rendered "dialogs" that are
  really styled windows) may not respond to `BM_CLICK` at all; for those, use
  [KeyboardUtils](../../keyboardutils/README.md) or MouseUtils's window-relative click methods. See the
  README's Notes & Caveats.
- Directly before the click the button is looked at again: it must still be in the same top-level
  window. The method does not know which text you expect, so a button that got another text is
  clicked. [`ClickDialogButtonByText`](#clickdialogbuttonbytext) also compares the text, and
  [`ClickDialogButtonById`](#clickdialogbuttonbyid) its ID. The other program can still change the
  button after that last look.
- The click is delivered via `SendMessageTimeout` with `SMTO_ABORTIFHUNG` (2-second time-out), so a
  hung target application aborts the click instead of blocking the robot forever.
- The other program can still change the button after that last look.
- `pollIntervalMs` below 1 counts as 1; `waitForEnabledMs: 0` looks only once.

## ClickDialogButtonById

Invokes a button by its control ID — a well-known `DialogButton` value cast to `int`, or a custom ID
from [`ListDialogControls`](ReadText.md#listdialogcontrols) — after it and its dialog became enabled.

**In:** hDialog, controlId [waitForEnabledMs = 500] [pollIntervalMs = 25]

**Out:** wasEnabled

**Example.** The go-to for RPA: most IDs come from inspecting the dialog once.

```csharp
dialog.ClickDialogButtonById(hWnd, (int)DialogButton.Yes, out _);   // a standard MessageBox button
dialog.ClickDialogButtonById(hWnd, 1001, out _);                    // a custom ID
```

**Limits**

- **`true` means found: `wasEnabled` says if it was clicked.** `false` when there is no control with
  that ID, or when directly before the click the ID belonged to another control; then nothing is
  clicked. `false` does not wait for the dialog to close: when the click is expected to close it,
  verify that with [`WaitForDialogToClose`](WaitForDialog.md#waitfordialogtoclose).
- **A `true` from a click does not prove a reaction**: see the limits of
  [`ClickButton`](#clickbutton).
- **The message boxes that Windows shows over Open/Save dialogs have buttons with control ID 0:**
  they are laid out by DirectUI, so this method cannot find their Yes/No/OK. Use
  [`ClickDialogButtonByText`](#clickdialogbuttonbytext). See
  [When the dialog stays open](FileDialogs.md#when-the-dialog-stays-open).
- The enabled waiting, the 2-second click time-out and `pollIntervalMs` are as in the limits of
  [`ClickButton`](#clickbutton).

## ClickDialogButtonByText

Finds a button on a dialog by its visible text and invokes it once, after it and its dialog became
enabled.

**In:** hDialog, buttonText [exactMatch = true] [waitForEnabledMs = 500] [pollIntervalMs = 25]

**Out:** wasEnabled. A `message` says why it was not found or not clicked.

**Example.** A part of the text is enough for a push button, e.g. `"Retry (3 left)"` or `"Details..."`:

```csharp
bool found = dialog.ClickDialogButtonByText(
    hWnd, "Retry", out bool wasEnabled, out string message, exactMatch: false);

if (!found)
    Console.WriteLine(message);
else if (!wasEnabled)
    Console.WriteLine("The button or its dialog is disabled, so it was not clicked.");
```

When closing the dialog is the outcome to observe, verify it separately:

```csharp
if (found && wasEnabled)
{
    bool closed = dialog.WaitForDialogToClose(hWnd, timeoutMs: 5000, pollIntervalMs: 100);
    // This confirms only that the original dialog handle disappeared.
}
```

Matching `"Yes"` finds the button whose text is `"&Yes"`: the `&` access-key mnemonic is stripped as
in [`FindButtonByText`](#findbuttonbytext).

**Limits**

- **`true` means found: `wasEnabled` says if the click was sent, not if the application acted on it.**
  It sends one click, and `message` is empty then. When it returns `false`, `message` says why: the text
  does not belong to any button, or the button changed or did not answer directly before the click.
  See also the limits of [`ClickButton`](#clickbutton).
- With `exactMatch: false`, a part of the text clicks only a **push button**: a check box, radio
  button or group box needs its whole text, so that `Accept` does not switch on
  `Accept marketing mail`. For those, give the whole text or use
  [`SetControlChecked`](SetValues.md#setcontrolchecked).
- When several controls match, a push button is clicked before a check box or radio button, and a
  group box last — also when only a part of the push button's text matches.
- Directly before the click the text of the button is read again and compared with yours, and it must
  still be a child of this dialog. If the text does not match, or the button does not answer, nothing
  is clicked and the result is `false` with a message. The other program can still change the button
  after that last look.
- On a dialog that answers slowly, the search stops after 30 seconds, as if there was no match.
- The enabled waiting, the 2-second click time-out and `pollIntervalMs` are as in the limits of
  [`ClickButton`](#clickbutton).

## A prompt that DialogUtils cannot dismiss

Some prompts are not dialogs of their own. A WinUI3/UWP app (e.g. the Windows 11 Notepad "Do you want
to save changes?" prompt) shows a XAML `ContentDialog` inside its existing top-level window: its
child windows are composition hosts, with no `Button`/`Static` HWND per on-screen control for
`ListDialogControls` to find or `ClickButton` to target. `FindDialog` still finds the window (the
prompt reuses the app's title), and `canDismiss` is then `false`.

The prompt is modal, so keyboard input goes to it regardless of the parent window's focus — drive it
with [KeyboardUtils](../../keyboardutils/README.md):

```csharp
bool found = dialog.FindDialog("helloworld.cs", out IntPtr hWnd, out bool canDismiss, exactMatch: false);
if (found && !canDismiss)
{
    keyboard.PressKey(VirtualKey.Enter, out _);   // activates the highlighted default button (Save)
    keyboard.PressKey(VirtualKey.Escape, out _);  // Cancel (closes the prompt, keeps the app open with changes unsaved)
    // "Don't Save": Tab to it, then Enter
    keyboard.PressKey(VirtualKey.Tab, out _);
    keyboard.PressKey(VirtualKey.Tab, out _);
    keyboard.PressKey(VirtualKey.Enter, out _);
}
```
