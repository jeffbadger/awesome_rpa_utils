# Paste and text

Some fields ignore typed keystrokes (IME-backed fields, rich editors, anything that mangles
`SendInput` characters), and pasting is the reliable alternative. But pasting means putting the text
on the clipboard, and that throws away whatever was there. These methods do the paste, put
everything back, and put text on the clipboard or read it.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, there was an error and `message` says what.
- After `Dispose` every method returns `false` with "The component has been disposed.".
- `text` may be empty (an empty paste is allowed) but may not be `null`.

> [!WARNING]
> **`true` from `PasteText` and `PasteTextToWindow` does not prove that the text arrived.**
> See [What true does not prove](#what-true-does-not-prove), and read the field back when it matters.

**On this page:** [PasteText](#pastetext) · [PasteTextToWindow](#pastetexttowindow) · [What true does not prove](#what-true-does-not-prove) · [GetClipboardText](#getclipboardtext) · [SetClipboardText](#setclipboardtext) · [ClearClipboard](#clearclipboard)

## PasteText

Puts the text on the clipboard, sends Ctrl+V to whatever has the keyboard focus, waits, and then puts back **everything** that was on the clipboard - images, files, formatted text, whatever it held, not just plain text.

**In:** text, [postPasteDelayMilliseconds = 100], [excludeFromHistory = true], [requireCompleteRestore = false]

**Out:** nothing

**Example.** The focus is already in the field; the automation pastes the order number and keeps the user's clipboard:

```csharp
if (!clipboard.PasteText("Ünïcode text, 日本語, and a very long paragraph...", out string message))
    Logger.Warn($"Paste failed: {message}");
```

With the options:

```csharp
clipboard.PasteText(text, out message,
    postPasteDelayMilliseconds: 250,   // slower target: give it longer to read the clipboard (0 to 10000)
    excludeFromHistory: true,          // the default: keep the text out of clipboard history
    requireCompleteRestore: true);     // refuse if something on the clipboard could not be put back
```

**Limits**

- **`true` does not prove that the text arrived.** Read the field back when it matters:
  [What true does not prove](#what-true-does-not-prove).
- **When only the restore failed, `false` does not mean that nothing was pasted.** The text is in
  the field already, and `message` says so. **Read the field before you try again:** a second
  `PasteText` pastes the same text over the field a second time.
- It does not find the field or take the focus - it sends Ctrl+V to whatever has it. If another
  window comes to the front, the text goes there. Put the focus in the field first (for example
  with WindowUtils or UIAutomationUtils); to have the window and the clipboard checked, use
  [`PasteTextToWindow`](#pastetexttowindow).
- In order, it saves every format on the clipboard, puts the text on it, sends Ctrl+V, waits
  `postPasteDelayMilliseconds` for the target to read it, and restores what was there. If the
  keystroke fails the clipboard is still restored; if the restore fails the message says so even
  though the paste worked; if both fail, both are reported.
- `postPasteDelayMilliseconds` is 0 to 10,000. A target reads the clipboard at its own pace, so a
  delay that is too short can make it paste the *restored* content. Raise it for slow or remote targets.
- `excludeFromHistory` marks the pasted text so Windows' clipboard history and cloud sync, and
  well-behaved clipboard monitors, do not record it. It is a request that those check for, not a
  guarantee: software that ignores the markers can still read the clipboard. If the text cannot
  be marked, it is not left on the clipboard: the method returns `false`, and the original content
  is put back (unless the restore also fails).
- `requireCompleteRestore`: if part of the clipboard cannot be copied (a GDI-object format, or a
  format its owner would not render; see [What is, and is not, copied](Snapshots.md#what-is-and-is-not-copied)),
  the default is to paste anyway and put back what could be copied. With this set, the method
  refuses instead, **before touching the clipboard**, and names what would be lost.
- Setting the text replaces everything else on the clipboard until the restore: for the length of
  the paste there is nothing else on it. What a copy from another program in that window can do:
  [What true does not prove](#what-true-does-not-prove).
- **A secret is better typed.** The text sits on the system clipboard for the length of the paste,
  where any process watching the clipboard can see it. For a password, type it
  (`KeyboardUtils.TypeTextToWindow`) instead.
- The restore and the set are writes like the others: [When the clipboard cannot be read](Snapshots.md#when-the-clipboard-cannot-be-read).

## PasteTextToWindow

The same paste as `PasteText`, but only into the window you name: just before the keystroke it checks that this window is in front and that the clipboard still holds the text, and sends nothing if one of them is wrong.

**In:** text, windowHandle, [postPasteDelayMilliseconds = 100], [excludeFromHistory = true], [requireCompleteRestore = false]

**Out:** nothing

**Example.** The handle comes from WindowUtils; the automation does not want the text to reach another window:

```csharp
if (!clipboard.PasteTextToWindow(text, hWnd.ToInt64(), out string message))
{
    Logger.Warn(message);   // starts with "Nothing was pasted" or "Ctrl+V was sent, but ..."
}
```

**Limits**

- **`true` does not prove that the text arrived.** Read the field back when it matters:
  [What true does not prove](#what-true-does-not-prove).
- **When only the restore failed, `false` does not mean that nothing was pasted.** The text is in
  the field already. **Read the field before you try again.**
- `windowHandle` is the handle of the window that must be in front, as a number
  (`IntPtr.ToInt64()`). 0 is refused. For the handle of a control, the window that holds the control
  must be in front. A dialog of the same program is another window.
- Before it touches the clipboard it checks the window, and just before the keystroke it checks
  two things again: the window is in front, and the clipboard still holds your text (and nothing
  beside it such as HTML or a file list). If one is wrong, nothing is sent, and the clipboard is
  not touched.
- If another program copies something before the original content is put back, that newer content stays on the
  clipboard, the original content is **not** put back, and the method returns `false`. `PasteText` puts the original back in
  that case too, over the newer copy. The target may already have pasted that newer copy in place of your text: the message
  then starts with "Ctrl+V was sent, but another program changed the clipboard", and says to check what the window received.
- What the checks cannot see:

  - which field in the window has the focus;
  - a focus change in the instant between the last check and the keystroke;
  - a copy made between saving the clipboard and setting the text: that copy is lost;
  - a Shift, Alt or Windows key that is held down, which makes another key combination of Ctrl+V;
  - a window that runs as administrator and ignores the keystroke: the method still returns `true`;
  - a target that reads the clipboard later than the delay, and so pastes the restored content.

- The same limits of the options as [`PasteText`](#pastetext): the delay, `excludeFromHistory`
  and `requireCompleteRestore`. A secret is better typed here too: the text is on the system
  clipboard for the length of the paste.

## What true does not prove

Windows accepted Ctrl+V, but the target reads the clipboard at its own pace, and nothing tells the
component when it has. The gap lasts from the last check until the target reads the clipboard. Three
things can happen in it:

- **Another copy comes in that gap before the clipboard is put back.** The target pastes that copy, not your text.
  The method returns `false` and says to check what the window received. `PasteTextToWindow` sees the newer copy (see
  [PasteTextToWindow](#pastetexttowindow)); `PasteText` returns `true` in this case as well, because it does not look for a
  newer copy. Measured: 4 of 50 pastes in a race test.
- **Another copy comes after the clipboard is put back, but before the target reads it.** The target pastes that copy,
  and the method returns `true`. The component cannot see this; it was not measured.
- **Another program has the clipboard open when the target reads.** The target cannot read it, so nothing is pasted,
  and the method still returns `true`. Measured: 8 of 25 pastes lost, with a clipboard monitor that opened the
  clipboard 1 ms after each change and kept it for 20 ms.

When it matters, read the field back (for example with UIAutomationUtils) and compare it with the
text. If it is wrong or empty, **read the field before you try again**: when a try failed with
"restoring the clipboard failed", the text is already in the field. If it is the text, clear the
field first, then paste again.

The numbers come from one test machine (Windows build 26300.10251) and a monitor made for the
test. They show that this happens, not how often it happens elsewhere.

## GetClipboardText

Reads the clipboard's text. Unicode text is preferred; a clipboard with only ANSI text is read in the system's ANSI code page.

**In:** nothing

**Out:** text, textAvailable

**Example.** After a copy in another application, the automation reads what it copied:

```csharp
if (clipboard.GetClipboardText(out string text, out bool textAvailable, out string message))
{
    if (textAvailable) { /* text may still be an empty string */ }
    else { /* the clipboard holds no text: an image, files, or nothing */ }
}
```

**Limits**

- An empty clipboard, or one holding only an image or files, is a **success** with `textAvailable`
  `false` - not an error. `text` is then an empty string.
- A read is limited by [`MaximumClipboardMegabytes`](Properties.md#maximumclipboardmegabytes):
  a clipboard whose text block is over it is refused, whole, before anything is given back; what
  Windows copies before the check is known: [MaximumClipboardMegabytes](Properties.md#maximumclipboardmegabytes).
- A read of a clipboard whose owner does not answer: [When the clipboard cannot be read](Snapshots.md#when-the-clipboard-cannot-be-read).
- The text is a plain string in the automation: it stays in memory until the garbage collector
  reuses it. To keep a secret from lingering, do not copy it, or read it only where it is needed:
  the component cannot overwrite it once it is out.

## SetClipboardText

Replaces the clipboard with the text alone; every other format is discarded - that is how the Windows clipboard works when anything is set.

**In:** text, [excludeFromHistory = false]

**Out:** nothing

**Example.** The automation hands a value to another application, and keeps a secret out of clipboard history and cloud sync:

```csharp
clipboard.SetClipboardText("value to hand to another application", out _);
clipboard.SetClipboardText(secret, out _, excludeFromHistory: true);
```

**Limits**

- Save first if the content must come back (see [SaveClipboard](Snapshots.md#saveclipboard)), or
  use [`PasteText`](#pastetext), which puts it back by itself.
- `excludeFromHistory` marks the content with the formats Windows' clipboard history and cloud
  sync, and well-behaved clipboard monitors, check. It is a request, not a guarantee: software that
  ignores the markers can still read the clipboard. If the content cannot be marked, it is not
  left on the clipboard: the method returns `false` and the clipboard is empty.
- A write that was given up on is taken back: the text is not put on the clipboard any more, and
  the clipboard is left empty. See [When the clipboard cannot be read](Snapshots.md#when-the-clipboard-cannot-be-read).

## ClearClipboard

Empties the clipboard.

**In:** nothing

**Out:** nothing

**Example.** The automation removes a secret from the clipboard after it was typed:

```csharp
clipboard.ClearClipboard(out _);
```

A write: [When the clipboard cannot be read](Snapshots.md#when-the-clipboard-cannot-be-read) says
what a write that was given up on leaves behind.
