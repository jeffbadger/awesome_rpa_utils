# ClipboardAutomation

A Pega Robot Studio-ready component (`ClipboardUtils`) for the Windows clipboard:

- **Save and restore everything on it** - every format, not just text - so an automation
  can use the clipboard without destroying what the user (or an earlier step) put there.
- **Paste text and put the clipboard back**, all of it. `KeyboardUtils.PasteText` can only
  restore plain text; anything else (an image, files, formatted text) is gone once it runs.
- **Wait for the clipboard to change**, or for a format to appear, instead of sleeping and hoping.
  A timeout in a wait is a normal outcome: `false` with `timedOut` set and no message.
- **Read and set a list of files**, the way Explorer's Copy and Cut do.
- **Keep a history of the last N things copied**, search it, and put an item back.

It uses the raw Win32 clipboard functions (no OLE), so it works from any thread, and nothing in
it needs a window or a message loop.

- Target framework: `net8.0-windows` and `net10.0-windows`
- Namespace: `ClipboardAutomation`
- Assembly: `ClipboardAutomation`

See the [Documentation](Documentation/README.md) folder for worked scenarios.

This component is fully standalone: it carries its own small `SendInput` code for the paste
keystroke rather than referencing [KeyboardUtils](../keyboardutils/README.md), like every
component in this repo.

## Enums

### `FileDropEffect`
What pasting a file list is asked to do, as the clipboard's `Preferred DropEffect` says:
`Copy` (1), `Move` (2, what Cut leaves), `Link` (4).

### `ClipboardHistoryMode`
What the history keeps of each copy: `TextOnly` (0, the default: text and file lists) or `AllFormats` (1: every
format, so an item restores completely).

## Constructors

| Constructor | Description |
|---|---|
| `ClipboardUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `ClipboardUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Properties

Examples and limits: [Properties](Documentation/Properties.md)

| Property | Type | Description |
|---|---|---|
| `MaximumClipboardMegabytes` | `int` | The most clipboard data one read will take, and that all saved snapshots together will hold, the names of the formats included (1 to 1024; default 128). A clipboard bigger than this is refused, never partly copied. **Can throw:** setting a number outside the range throws, and an exception ends the automation. No method sets it and returns `false` instead: set it in the designer, and check a number that comes from data before you set it. |

## Methods

Every method returns `bool` (success) with an `out string message` explaining why on failure,
and never throws. A timeout in a wait is a normal outcome, not an error: it returns `false`
with `timedOut` set and no message.

### Snapshots

Examples and limits: [Snapshots](Documentation/Snapshots.md)

A snapshot is a named copy of everything on the clipboard, held in this component's memory.

| Method | Signature | Description |
|---|---|---|
| `SaveClipboard` | `bool SaveClipboard(string snapshotName, out string message, bool requireCompleteCopy = false)` | Keeps a copy of every format on the clipboard under a name. Does not change the clipboard. |
| `RestoreClipboard` | `bool RestoreClipboard(string snapshotName, out string message)` | Puts a saved copy back, replacing the clipboard's contents in every format, in the original order. The copy is kept. |
| `HasSnapshot` | `bool HasSnapshot(string snapshotName, out bool exists, out string message)` | Whether a copy with this name is being kept. |
| `DiscardSnapshot` | `bool DiscardSnapshot(string snapshotName, out string message)` | Discards a copy, overwriting its bytes in memory. |
| `ClearSnapshots` | `bool ClearSnapshots(out string message)` | Discards every copy. |
| `GetSnapshotInfoJson` | `bool GetSnapshotInfoJson(string snapshotName, out string infoJson, out string message)` | Describes a copy as JSON: its formats and sizes, and anything left out and why. |
| `ListSnapshotsJson` | `bool ListSnapshotsJson(out string snapshotsJson, out string message)` | Lists the copies, oldest first, as JSON. |

### Text and paste

Examples and limits: [Paste and text](Documentation/Paste.md)

PasteText keeps what was on the clipboard; `KeyboardUtils.PasteText` can only restore plain text.

| Method | Signature | Description |
|---|---|---|
| `PasteText` | `bool PasteText(string text, out string message, int postPasteDelayMilliseconds = 100, bool excludeFromHistory = true, bool requireCompleteRestore = false)` | Puts the text on the clipboard, sends Ctrl+V, then restores **everything** that was on the clipboard. `true` does not prove that the text arrived; read the field before a second try. See [Paste](Documentation/Paste.md). |
| `PasteTextToWindow` | `bool PasteTextToWindow(string text, long windowHandle, out string message, int postPasteDelayMilliseconds = 100, bool excludeFromHistory = true, bool requireCompleteRestore = false)` | The same, but only into the window you name: it sends nothing if another window is in front, or if the clipboard no longer holds the text. `true` does not prove that the text arrived; read the field before a second try. See [Paste](Documentation/Paste.md). |
| `GetClipboardText` | `bool GetClipboardText(out string text, out bool textAvailable, out string message)` | Reads the clipboard's text. An empty clipboard is a success with `textAvailable` false. |
| `SetClipboardText` | `bool SetClipboardText(string text, out string message, bool excludeFromHistory = false)` | Replaces the clipboard with the text alone. Optionally keeps it out of clipboard history. |
| `ClearClipboard` | `bool ClearClipboard(out string message)` | Empties the clipboard. |

### Formats and change detection

Examples and limits: [Waiting for the clipboard](Documentation/Waiting.md)

| Method | Signature | Description |
|---|---|---|
| `GetClipboardSequenceNumber` | `bool GetClipboardSequenceNumber(out long sequenceNumber, out string message)` | The clipboard's sequence number, which changes whenever its contents change. |
| `GetFormatsJson` | `bool GetFormatsJson(out string formatsJson, out string message)` | The formats on the clipboard, in order, as JSON. Does not ask the clipboard's owner to produce any data. |
| `IsFormatAvailable` | `bool IsFormatAvailable(string formatName, out bool available, out string message)` | Whether a format (`CF_HDROP`, `DIB`, `15`, `HTML Format`...) is on the clipboard. |
| `WaitForClipboardChange` | `bool WaitForClipboardChange(int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Waits for the clipboard to change, measured from the call. `false` with `timedOut` set and no message means that the time ran out. |
| `WaitForClipboardChangeSince` | `bool WaitForClipboardChangeSince(long sequenceNumber, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Waits until the sequence number differs from one read earlier, so a change made before the wait began is not missed. `false` with `timedOut` set and no message means that the time ran out. |
| `WaitForClipboardFormat` | `bool WaitForClipboardFormat(string formatName, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Waits until a format is on the clipboard (returns at once if it already is). `false` with `timedOut` set and no message means that the time ran out. |

### File lists

Examples and limits: [File lists](Documentation/FileLists.md)

| Method | Signature | Description |
|---|---|---|
| `GetFileDropListJson` | `bool GetFileDropListJson(out string pathsJson, out int count, out FileDropEffect effect, out string message)` | The files on the clipboard as a JSON array, with the copy/move effect. No file list is a success with count 0. |
| `GetFileDropListText` | `bool GetFileDropListText(out string paths, out int count, out FileDropEffect effect, out string message)` | The same, one path per line. Returns `false` if a path has a line break in it. |
| `SetFileDropList` | `bool SetFileDropList(string paths, FileDropEffect effect, out string message, bool requireExisting = true)` | Puts a list of files (one full path per line) on the clipboard for a copy or move paste. Relative paths and device paths are refused. |
| `SetFileDropListJson` | `bool SetFileDropListJson(string pathsJson, FileDropEffect effect, out string message, bool requireExisting = true)` | The same, from a JSON array of paths. |

### History

Examples and limits: [Clipboard history](Documentation/History.md)

Keeps the last N things copied, from a background thread.
Item 0 is always the newest. `maxItems` has no default: it is required (1 to 1000).

| Method | Signature | Description |
|---|---|---|
| `StartClipboardHistory` | `bool StartClipboardHistory(int maxItems, out string message, ClipboardHistoryMode mode = ClipboardHistoryMode.TextOnly, int pollIntervalMs = 250, bool captureCurrent = false)` | Starts recording every new copy, keeping the last `maxItems`. |
| `StopClipboardHistory` | `bool StopClipboardHistory(out string message)` | Stops recording. The items are kept. |
| `GetClipboardHistoryCount` | `bool GetClipboardHistoryCount(out int count, out string message)` | How many items are kept. |
| `GetClipboardHistoryStatusJson` | `bool GetClipboardHistoryStatusJson(out string statusJson, out string message)` | Whether it is running, its settings, and counts (recorded, skipped, failed, last error). |
| `GetClipboardHistoryJson` | `bool GetClipboardHistoryJson(int maxEntries, out string historyJson, out string message, bool includeText = false)` | Lists the newest items as JSON. Text is left out unless asked for. |
| `GetClipboardHistoryText` | `bool GetClipboardHistoryText(int index, out string text, out bool textAvailable, out string message)` | The text of one item. |
| `FindClipboardHistoryIndex` | `bool FindClipboardHistoryIndex(string searchText, out int index, out string message, bool matchCase = false, int startIndex = 0)` | The index of the newest item whose text or file paths contain the text (-1 if none). |
| `SearchClipboardHistoryJson` | `bool SearchClipboardHistoryJson(string searchText, out string historyJson, out string message, bool matchCase = false, int maxEntries = 50, bool includeText = false)` | Lists every matching item as JSON, each with its index. |
| `RestoreClipboardHistoryItem` | `bool RestoreClipboardHistoryItem(int index, out string message, bool requireCompleteRestore = false)` | Puts an item back on the clipboard (complete in `AllFormats` mode unless a format could not be copied; optionally refuses such an item). Not recorded again. |
| `DiscardClipboardHistoryItem` | `bool DiscardClipboardHistoryItem(int index, out string message)` | Removes one item, overwriting the bytes it kept (its text and file paths are dropped, not overwritten; see the notes). |
| `ClearClipboardHistory` | `bool ClearClipboardHistory(out string message)` | Removes every item. |

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **Setting anything replaces the clipboard.** `SetClipboardText` and `SetFileDropList` discard every
  other format (that is how the Windows clipboard works). Use `SaveClipboard` first, or `PasteText`,
  if the content must come back.
- **A clipboard owner that stops answering cannot hang the automation.** Reads give up instead,
  and a save can also be refused at once: what the readings and writes then leave behind is at
  [When the clipboard cannot be read](Documentation/Snapshots.md#when-the-clipboard-cannot-be-read).
- **Every program in the session can read the clipboard**, and can replace what is on it at any time.
- **The clipboard is machine-wide state.** Two automations, or an automation and a person, using it at
  once will interfere, exactly as with any clipboard use.
- **Only one program at a time has the clipboard open.** While the component has it open, every other program is kept
  out, also another robot with this component. The other one tries again for about a quarter of a second, and then its
  method returns `false` with "another application is holding it".
- **The history holds whatever was copied**, which can include passwords. What is skipped, and the two
  limits of that rule: [What is and is not recorded](Documentation/History.md#what-is-and-is-not-recorded);
  the wipe of what you keep and read: [Cautions for a history](Documentation/History.md#cautions-for-a-history).
- **Members with their own limits.** Read them before you use the member:
  - Properties: [`MaximumClipboardMegabytes`](Documentation/Properties.md#maximumclipboardmegabytes)
  - Snapshots: [`SaveClipboard`](Documentation/Snapshots.md#saveclipboard), [`RestoreClipboard`](Documentation/Snapshots.md#restoreclipboard), [`DiscardSnapshot`](Documentation/Snapshots.md#discardsnapshot), [`ClearSnapshots`](Documentation/Snapshots.md#clearsnapshots), [`GetSnapshotInfoJson`](Documentation/Snapshots.md#getsnapshotinfojson)
  - Text and paste: [`PasteText`](Documentation/Paste.md#pastetext), [`PasteTextToWindow`](Documentation/Paste.md#pastetexttowindow), [`GetClipboardText`](Documentation/Paste.md#getclipboardtext), [`SetClipboardText`](Documentation/Paste.md#setclipboardtext)
  - Formats and change detection: [`GetFormatsJson`](Documentation/Waiting.md#getformatsjson), [`IsFormatAvailable`](Documentation/Waiting.md#isformatavailable), [`WaitForClipboardChange`](Documentation/Waiting.md#waitforclipboardchange), [`WaitForClipboardChangeSince`](Documentation/Waiting.md#waitforclipboardchangesince), [`WaitForClipboardFormat`](Documentation/Waiting.md#waitforclipboardformat)
  - File lists: [`GetFileDropListJson`](Documentation/FileLists.md#getfiledroplistjson-getfiledroplisttext), [`GetFileDropListText`](Documentation/FileLists.md#getfiledroplistjson-getfiledroplisttext), [`SetFileDropList`](Documentation/FileLists.md#setfiledroplist-setfiledroplistjson), [`SetFileDropListJson`](Documentation/FileLists.md#setfiledroplist-setfiledroplistjson)
  - History: [`StartClipboardHistory`](Documentation/History.md#startclipboardhistory), [`StopClipboardHistory`](Documentation/History.md#stopclipboardhistory), [`GetClipboardHistoryJson`](Documentation/History.md#getclipboardhistoryjson), [`GetClipboardHistoryText`](Documentation/History.md#getclipboardhistorytext), [`FindClipboardHistoryIndex`](Documentation/History.md#findclipboardhistoryindex), [`SearchClipboardHistoryJson`](Documentation/History.md#searchclipboardhistoryjson), [`RestoreClipboardHistoryItem`](Documentation/History.md#restoreclipboardhistoryitem), [`DiscardClipboardHistoryItem`](Documentation/History.md#discardclipboardhistoryitem), [`ClearClipboardHistory`](Documentation/History.md#clearclipboardhistory)
