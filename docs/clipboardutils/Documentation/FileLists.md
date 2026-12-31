# File lists

When you select files in Explorer and press Copy or Cut, the clipboard receives a **file list**
(`CF_HDROP`) and a note of whether a paste should copy or move them (the `Preferred DropEffect`).
These methods read that, and put a list on the clipboard the same way, so that a paste in Explorer
(or any application that takes files) copies or moves them.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, there was an error and `message` says what.
- After `Dispose` every method returns `false` with "The component has been disposed.".
- Reading a list is a read of clipboard data; setting one is a write:
  see [When the clipboard cannot be read](Snapshots.md#when-the-clipboard-cannot-be-read).

**On this page:** [GetFileDropListJson, GetFileDropListText](#getfiledroplistjson-getfiledroplisttext) · [SetFileDropList, SetFileDropListJson](#setfiledroplist-setfiledroplistjson)

## GetFileDropListJson, GetFileDropListText

Read the list of files on the clipboard: the paths, with the Copy/Move effect that a paste is asked to do.

- `GetFileDropListJson`: the paths as a JSON array of strings.
- `GetFileDropListText`: the paths as text, one path per line.

**In:** nothing

**Out:** pathsJson, or paths; both with count and effect

**Example.** The automation waits for the copy, then reads what was copied and where a paste would put it:

```csharp
clipboard.WaitForClipboardFormat("CF_HDROP", 30000, 100, out _, out _);
if (clipboard.GetFileDropListJson(out string json, out int count, out FileDropEffect effect, out string message))
{
    if (count == 0) { /* the clipboard holds no file list */ }
    else { /* json: ["C:\\Reports\\a.csv","C:\\Reports\\b.csv"]; effect: Copy or Move */ }
}

clipboard.GetFileDropListText(out string paths, out count, out effect, out _);   // one path per line
```

**Limits**

- `GetFileDropListJson, GetFileDropListText`: no file list is a **success** with `count` 0, not an
  error. That is also how a Move of a file list reads: the clipboard still holds the list after Cut.
- The paths come from another program. Check them before you use them; they name whatever that
  program copied, which can be anywhere.
- `effect` is what a paste is asked to do: **Move** after Cut, **Copy** after Copy, and Copy when
  the clipboard does not say. **If the `Preferred DropEffect` cannot be read, the list is reported
  as a Copy**: the safe choice, because a wrong Move would delete the source files.
- `GetFileDropListText`: when a path has a line break in it (no real Windows file has one), the
  method returns `false`, because that path would look like two; `count` is then still the real
  number. `GetFileDropListJson` gives such a path as one entry: read with it when a line break is possible.
- `GetFileDropListText` gives an empty string when there is no list.

## SetFileDropList, SetFileDropListJson

Put a list of files on the clipboard for a paste, the way Explorer's Copy and Cut do.

- `SetFileDropList`: the paths as text, one path per line.
- `SetFileDropListJson`: the paths as a JSON array of path strings.

**In:** paths (or pathsJson), effect, [requireExisting = true]

**Out:** nothing

**Example.** An upload dialog in a legacy application accepts files pasted into it; the automation puts the list there and pastes:

```csharp
clipboard.SetFileDropList(
    @"C:\Reports\claims-2026-09.csv" + "\r\n" + @"C:\Reports\claims-2026-09.pdf",
    FileDropEffect.Copy, out string message);
// ...focus the target folder or window and paste (Ctrl+V, or KeyboardUtils)...
```

`SetFileDropListJson` takes a JSON array of path strings instead, for a list held in a JSON value:
`["C:\\Reports\\a.csv","C:\\Reports\\b.csv"]`; it must be an array of strings, and anything else is refused.

**Limits**

- `effect`: what a paste is asked to do. **Copy** - a paste copies the files; **Move** - a paste
  moves them, as after Cut (the files stay where they are until something pastes); **Link** - a
  paste makes shortcuts.
- The paths may be files or folders, one per line (either line break; blank lines and surrounding
  quotes are ignored). Wildcards, invalid characters, an empty list, and more than 100,000 paths are refused.
- `SetFileDropListJson`: empty input, JSON that is not an array, and an array with a null entry are
  refused, each with a message; a path may be empty between the quotes (its line is then ignored).
- Give full paths (`C:\Reports\a.csv` or `\\server\share\a.csv`). A relative path is refused, and
  so are `C:a.csv` and `\a.csv`: they would be taken from the current folder or drive of the host
  program. A device path (`\\.\...`) is refused too.
- `requireExisting` (default `true`) refuses a path that does not exist, since pasting it would fail
  later and confusingly; the message lists up to five missing paths. Pass `false` to put paths on the
  clipboard for files that will exist by the time something pastes them.
- **A path that names a pipe is refused, also with `requireExisting` = `false`.** On Windows, a path
  can name a pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`, and already
  the question if it exists can connect to that program.
- **Setting anything replaces the clipboard:** every other format is discarded - that is how the
  Windows clipboard works when anything is set. Use [`SaveClipboard`](Snapshots.md#saveclipboard)
  first if the content must come back. Nothing is copied, moved or deleted by the call itself: only
  the list is put on the clipboard, and a Move takes effect when something pastes it.
  **Verified against real Explorer:** with a Copy list, pasting into a folder copies the files and
  leaves the originals; with a Move list, pasting moves them.
- A write: [When the clipboard cannot be read](Snapshots.md#when-the-clipboard-cannot-be-read) says
  what a write that was given up on leaves behind.
