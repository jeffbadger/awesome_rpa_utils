# Clipboard history

The history keeps the last N things copied to the clipboard, from a background thread of its own,
so a step that is busy (or blocked in a long wait) does not stop it noticing a copy. Item 0 is
always the newest. It is in memory only: nothing is written to disk, and it is gone when the
component is disposed or the process ends.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, there was an error and `message` says what.
- After `Dispose` every method returns `false` with "The component has been disposed.". Disposing
  the component discards every item (see [Cautions for a history](#cautions-for-a-history)).
- Indexes shift when a new item arrives: use an index straight after finding it.

**On this page:** [StartClipboardHistory](#startclipboardhistory) · [StopClipboardHistory](#stopclipboardhistory) · [GetClipboardHistoryCount](#getclipboardhistorycount) · [GetClipboardHistoryStatusJson](#getclipboardhistorystatusjson) · [GetClipboardHistoryJson](#getclipboardhistoryjson) · [GetClipboardHistoryText](#getclipboardhistorytext) · [FindClipboardHistoryIndex](#findclipboardhistoryindex) · [SearchClipboardHistoryJson](#searchclipboardhistoryjson) · [RestoreClipboardHistoryItem](#restoreclipboardhistoryitem) · [DiscardClipboardHistoryItem](#discardclipboardhistoryitem) · [ClearClipboardHistory](#clearclipboardhistory) · [What is and is not recorded](#what-is-and-is-not-recorded) · [Cautions for a history](#cautions-for-a-history)

## StartClipboardHistory

Starts recording every new copy, from a background thread of its own, keeping the last `maxItems`.

**In:** maxItems, [mode = ClipboardHistoryMode.TextOnly], [pollIntervalMs = 250], [captureCurrent = false]

**Out:** nothing

**Example.** The automation gives the user back what they copied during a long form run, and looks for the invoice number that was copied:

```csharp
clipboard.StartClipboardHistory(maxItems: 20, out string message);
// ... steps that copy and paste ...
if (clipboard.FindClipboardHistoryIndex("invoice", out int index, out message) && index >= 0)
    clipboard.RestoreClipboardHistoryItem(index, out message);
```

**Limits**

- `maxItems` has no default: it is required, and 1 to 1000. Each item costs memory: text only is
  small; `AllFormats` also keeps images and the data of every format. Pick what you need.
- `mode`: `TextOnly` (the default) keeps the text and any file list, and never asks the copying
  application for anything else. `AllFormats` keeps every format, so an item restores completely
  (an image comes back as an image). `AllFormats` asks the copying application for every format:
  that makes an application which copies lazily (Excel, most OLE sources) produce all of them at
  each copy, which can be slow for big copies. `TextOnly` does not.
- `pollIntervalMs` is how often to look for a change, 25 to 60,000. A copy that was replaced within
  one poll interval is missed; lower it to catch faster changes.
- `captureCurrent` also records what is on the clipboard right now; the default records only what
  is copied from now on.
- Starting twice is refused until [`StopClipboardHistory`](#stopclipboardhistory): call it first to
  change the settings.
- What is recorded and what is not: [What is and is not recorded](#what-is-and-is-not-recorded).
  A history holds whatever was copied, which can include passwords:
  [Cautions for a history](#cautions-for-a-history).
- Items count against [`MaximumClipboardMegabytes`](Properties.md#maximumclipboardmegabytes),
  separately from saved snapshots, and the oldest items are dropped to stay under it.

## StopClipboardHistory

Stops watching the clipboard. The items already recorded are kept.

**In:** nothing

**Out:** nothing

**Example.** The form run is over; the automation keeps what was copied for the final report:

```csharp
clipboard.StopClipboardHistory(out _);
clipboard.GetClipboardHistoryText(0, out string lastCopied, out _, out _);
```

**Limits**

- Stopping is a success also when the history was not running. `false` only means that the
  component is disposed.
- The items stay in memory until [`ClearClipboardHistory`](#clearclipboardhistory), or until the
  component is disposed; stopping does not wipe anything.

## GetClipboardHistoryCount

How many items the history holds now.

**In:** nothing

**Out:** count

**Example.** The automation skips its lookup when nothing was copied at all:

```csharp
clipboard.GetClipboardHistoryCount(out int count, out _);
if (count == 0) return;   // nothing was copied
```

The count is 0 to the number asked for in `StartClipboardHistory`; the oldest are dropped as new
items arrive, so it never goes past that. It stays at its value after the recording stops.

## GetClipboardHistoryStatusJson

Whether the history is running, its settings, and counts of what it has recorded, skipped and failed, as JSON.

**In:** nothing

**Out:** statusJson

**Example.** A step that copies was slower than usual: the status says whether the history failed to read something:

```csharp
clipboard.GetClipboardHistoryStatusJson(out string json, out _);
// {"running":true,"mode":"TextOnly","maxItems":20,"pollIntervalMs":250,"count":4,"totalBytes":118840,
//  "recorded":7,"skippedExcluded":2,"skippedTooLarge":1,"failed":0,"lastError":""}
```

The fields: `running`, `mode`, `maxItems`, `pollIntervalMs`, `count` (what is kept now),
`totalBytes` of all items and the names of their formats included, `recorded` (added since it
started), `skippedExcluded` (marked to stay out of clipboard history), `skippedTooLarge`,
`failed` (could not be read after retries) and `lastError`. What each count means:
[What is and is not recorded](#what-is-and-is-not-recorded).

## GetClipboardHistoryJson

Lists the newest items as JSON, item 0 first. The text is left out unless you ask for it.

**In:** maxEntries, [includeText = false]

**Out:** historyJson

**Example.** The automation logs what the last copies were, without their text:

```csharp
clipboard.GetClipboardHistoryJson(10, out string json, out _);
// [{"index":0,"capturedUtc":"...","formats":["CF_UNICODETEXT"],"hasText":true,"textLength":12,
//   "fileCount":0,"bytes":62,"complete":true}, ...]
```

**Limits**

- `maxEntries` is how many of the newest items to list, 1 to 1,000; anything else is refused.
- With `includeText` the list also has each item's `text` and `files`, with the text shortened to
  120 characters; [`GetClipboardHistoryText`](#getclipboardhistorytext) gives all of it. Without it
  the list does not show what was copied - but it does show the **length** of the text and the
  names of the formats, so a password copied as plain text is still visible there.
- Each entry has `index` (its position in the whole history), `capturedUtc`, `formats`,
  `hasText`, `textLength`, `fileCount`, `effect` (when there are files), `bytes` and `complete`.
  `bytes` is the data only; the names of the formats count towards
  [`MaximumClipboardMegabytes`](Properties.md#maximumclipboardmegabytes) as well.
- `complete` is `false` when an `AllFormats` item was captured with a format left out, and
  [`requireCompleteRestore`](#restoreclipboardhistoryitem) on it would refuse the restore.

## GetClipboardHistoryText

The text of one item. A file-only item answers with `textAvailable` - `false`.

**In:** index

**Out:** text, textAvailable

**Example.** The automation logs how much text the newest copy had, so a step that should copy something is seen to have copied:

```csharp
if (clipboard.GetClipboardHistoryText(0, out string text, out bool hadText, out _))
    Logger.Log(hadText ? "the newest copy had text, " + text.Length + " characters" : "no text");
// the text itself is not logged: a copy can be a password
```

**Limits**

- Index 0 is the newest; an index that is not in the history gives `false`.
- An item held in `TextOnly` mode keeps its text and file lists; an `AllFormats` item keeps its
  text too, so this method works with both.
- The text is a plain string in the automation: it stays in memory until the garbage collector
  reuses it. The component cannot overwrite it once it is out:
  [Cautions for a history](#cautions-for-a-history).

## FindClipboardHistoryIndex

The index of the newest item whose text or file paths contain the text, -1 if none does. A search that finds nothing is still a success.

**In:** searchText, [matchCase = false], [startIndex = 0]

**Out:** index

**Example.** The automation looks for the first item that mentions an invoice, and if there is none moves on:

```csharp
if (clipboard.FindClipboardHistoryIndex("invoice", out int index, out string message))
{
    if (index < 0) { /* no item mentions an invoice */ }
    else clipboard.GetClipboardHistoryText(index, out string text, out _, out _);
}
// the next match, if there is one:
clipboard.FindClipboardHistoryIndex("invoice", out int next, out _, startIndex: index + 1);
```

**Limits**

- The search is a plain "contains", not a pattern. It reads the text and the file paths of each
  item, newest first, and stops at the first match.
- `searchText` must not be empty, and `startIndex` must not be negative: otherwise the method
  returns `false` with a message, and `index` is then -1 without saying anything.
- The index shifts when a new item arrives: use it straight after finding it, or search again.

## SearchClipboardHistoryJson

Lists the items whose text or file paths contain the text, newest first, each with its `index` in the whole history.

**In:** searchText, [matchCase = false], [maxEntries = 50], [includeText = false]

**Out:** historyJson

**Example.** The automation lists every copied invoice number that the run saw:

```csharp
clipboard.SearchClipboardHistoryJson("invoice", out string json, out _);
// [{"index":2,"capturedUtc":"...","formats":["CF_UNICODETEXT"],"hasText":true,"textLength":28, ...}]
```

**Limits**

- The search is a plain "contains", not a pattern, as in
  [`FindClipboardHistoryIndex`](#findclipboardhistoryindex); `searchText` must not be empty, and an
  empty search text is refused.
- `maxEntries` is how many matches to list at most, 1 to 1,000 (50 when you do not set it);
  anything else is refused.
- The list is in the shape of [`GetClipboardHistoryJson`](#getclipboardhistoryjson), and each
  entry's `index` is its position in the whole history; indexes shift when a new item arrives.

## RestoreClipboardHistoryItem

Puts an item back on the clipboard. The history does not record this itself.

**In:** index, [requireCompleteRestore = false]

**Out:** nothing

**Example.** The user copied a long file path, another step overwrote the clipboard, and the automation puts it back:

```csharp
if (clipboard.RestoreClipboardHistoryItem(0, out string message))
    clipboard.ClearClipboardHistory(out _);   // then wipe the trail
```

**Limits**

- Index 0 is the newest; an index that is not in the history gives `false` with a message, and the
  clipboard is untouched.
- An `AllFormats` item comes back complete unless it was captured with a format left out (its
  `complete` field in the list says so). A `TextOnly` item comes back as its files, with their
  Copy/Move effect, if it had any, otherwise as its text.
- `requireCompleteRestore` refuses (and leaves the clipboard untouched) an item that was captured
  with a format left out, instead of putting back what it kept.
- A restored item is put back as a write:
  [When the clipboard cannot be read](Snapshots.md#when-the-clipboard-cannot-be-read) says what a
  write that was given up on leaves behind. The restore is not recorded again as a copy.

## DiscardClipboardHistoryItem

Removes one item, overwriting the bytes it kept.

**In:** index

**Out:** nothing

**Example.** The automation keeps the history but removes the item that holds an unmarked password:

```csharp
clipboard.DiscardClipboardHistoryItem(0, out _);
```

**Limits**

- Index 0 is the newest; an index that is not in the history gives `false`. The items after it
  shift one place towards 0.
- The copied **bytes** of the item (all-formats items keep bytes) are overwritten. Its **text and
  file paths are .NET strings, which cannot be overwritten in place**: they are dropped, and stay
  in memory until the garbage collector reuses them. More:
  [Cautions for a history](#cautions-for-a-history).

## ClearClipboardHistory

Removes every item, overwriting the bytes it kept.

**In:** nothing

**Out:** nothing

**Example.** The history is only wanted around one long step:

```csharp
clipboard.StartClipboardHistory(20, out _);
// ... the step ...
clipboard.StopClipboardHistory(out _);
clipboard.ClearClipboardHistory(out _);
```

**Limits**

- Wiping is a success also when there were no items.
- The recording goes on if it was running. A copy made just before the clear may have been noticed
  only in the same moment: it is treated as part of what is cleared.
- The copied **bytes** are overwritten, and an item's text and file paths are dropped, not
  overwritten in place: [Cautions for a history](#cautions-for-a-history).

## What is and is not recorded

- **Everything copied by someone else** (a person, or another application).
- **Never what this component puts on the clipboard itself**: `PasteText`, `SetClipboardText`, `ClearClipboard`,
  `RestoreClipboard`, `SetFileDropList` and `SetFileDropListJson`, and `RestoreClipboardHistoryItem`
  are not recorded. A copy made just before one of them is still recorded first, before it is overwritten.
- **Two limits of that rule.** After a write, the component looks at the clipboard again to see that its own content is still
  there. A copy that a program without a window makes in the instant before that look is not recorded if it is the same text or
  the same files.
  After the restore of a snapshot or an `AllFormats` item without text and files, such as an image, the same formats are enough.
  And if another program keeps the clipboard open for more than about 0.2 seconds just then, the look is not possible: the
  component's own text can then be recorded, or counted in `skippedExcluded`. The same goes for the text of a paste when the
  old content could not be put back.
- **Content that asks to be kept out of clipboard history** (`ExcludeClipboardContentFromMonitorProcessing`,
  `CanIncludeInClipboardHistory` = 0, `CanUploadToCloudClipboard` = 0, which is what password managers set) is
  skipped without being read; `skippedExcluded` counts them. If such a marker is there but cannot be read,
  or is not a readable non-zero number, the copy is skipped too, never kept. If a program adds the marker only
  after the copy was recorded, the item is removed again. See the next point.
- **The older marker `Clipboard Viewer Ignore`** is honored too, whatever its data: such a copy is skipped and
  counted in the same way. Windows' own history (Win+V) does not honor it and keeps such a copy.
- **A late marker can remove a harmless item.** Marked content removes the newest item when that item was recorded directly
  before it, the same window owns the clipboard, and all formats of the item are still there. The marked content itself is not
  read, so a program that copies plain text and then a password with the same formats looks the same: the plain text is lost
  from the history too. Programs that leave no owner window cannot be told apart: they count as the same owner. This component,
  for example in another robot, is one of them.
  An item that something else was copied after stays.
- **The same thing copied twice in a row** is one item.
- Emptying the clipboard is not an item.
- A copy over [`MaximumClipboardMegabytes`](Properties.md#maximumclipboardmegabytes) is skipped
  (`skippedTooLarge`), and the oldest items are dropped to keep the history under that limit
  (separately from saved snapshots). A `TextOnly` item keeps the first 256 format names, and then
  one entry such as `(+12 more)`. While the program that owns the clipboard does not answer, the
  copy is not read: the history tries again, three times in all, and then counts it as `failed`.
  That Windows still copies such a big block into the robot's process first is said at
  [`MaximumClipboardMegabytes`](Properties.md#maximumclipboardmegabytes).

## Cautions for a history

- **A history holds whatever was copied, passwords included** (from software that does not mark them). Use
  `TextOnly` unless you need the other formats and call `ClearClipboardHistory` when done. Discarding,
  clearing and disposing overwrite the copied *bytes* (all-formats items), but an item's **text and file
  paths are .NET strings, which cannot be overwritten**: they are only dropped, and remain in memory until the
  garbage collector reuses it. The same is true of the text you read out. If a secret must not linger, keep it
  out of the history (`excludeFromHistory`, or do not run the history around it) and prefer typing it.
- **A copy with no marker is always recorded, also when it comes from a password manager.** For example,
  `keepassxc-cli clip` (KeePassXC 2.8.0) sets no marker, and Win+V records it too. A copy from the KeePassXC
  window has the markers and is left out. No code can tell an unmarked password from other text.
- **It polls rather than being notified.** A copy replaced within one poll interval is missed; lower
  `pollIntervalMs` to catch faster changes.
- **Stopping keeps the items.** They stay in memory until `ClearClipboardHistory`, or until the component is disposed.
- **Nothing is written to disk.** The history is gone when the component is disposed or the process ends.
