# Snapshots

The Windows clipboard holds one thing at a time, in as many formats as the application that
copied it chose to offer: plain text, formatted text, an image, a list of files, and often
private formats only that application understands. Setting new content throws all of it away.

A **snapshot** is a named copy of everything on the clipboard, kept in this component's memory,
that you can put back later. It is memory only: it does not survive the automation ending, and
is not shared between component instances. Names are not empty, at most 64 characters, and
unique ignoring case.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, there was an error and `message` says what.
- After `Dispose` every method returns `false` with "The component has been disposed.". Disposing
  also wipes every copy (see [Secrets in a snapshot](#secrets-in-a-snapshot)).

**On this page:** [SaveClipboard](#saveclipboard) · [RestoreClipboard](#restoreclipboard) · [HasSnapshot](#hassnapshot) · [DiscardSnapshot](#discardsnapshot) · [ClearSnapshots](#clearsnapshots) · [GetSnapshotInfoJson](#getsnapshotinfojson) · [ListSnapshotsJson](#listsnapshotsjson) · [What is, and is not, copied](#what-is-and-is-not-copied) · [When the clipboard cannot be read](#when-the-clipboard-cannot-be-read) · [Secrets in a snapshot](#secrets-in-a-snapshot)

## SaveClipboard

Keeps a copy of everything on the clipboard - text, images, formatted text, files, every format - under a name, without changing the clipboard.

**In:** snapshotName, [requireCompleteCopy = false]

**Out:** nothing

**Example.** An automation needs the clipboard to move a value between two applications, but the person running it may have a screenshot on the clipboard that they are about to paste into an email:

```csharp
if (!clipboard.SaveClipboard("before", out string message))
{
    Logger.Warn($"Did not touch the clipboard: {message}");
    return;
}

clipboard.SetClipboardText(orderNumber, out _);
// ... a step that pastes it, or copies something else ...

clipboard.RestoreClipboard("before", out message);   // the screenshot is back, in every format
clipboard.DiscardSnapshot("before", out _);          // and the saved copy is overwritten
```

**Limits**

- The name is not empty, at most 64 characters, and unique ignoring case. Saving under a name
  that is already used replaces that copy; its own bytes are wiped and do not count twice.
- Saving does not change the clipboard. The copy is kept until you discard it, so it can be
  restored more than once. An empty clipboard is a valid copy: restoring it empties the clipboard.
- What is left out, and what can be lost: [What is, and is not, copied](#what-is-and-is-not-copied).
  With `requireCompleteCopy` the method refuses whole (and keeps nothing) when part of the clipboard could not be copied, instead of carrying on.
- The copy is limited by [`MaximumClipboardMegabytes`](Properties.md#maximumclipboardmegabytes):
  a clipboard over the limit is refused - `message` names the format that did not fit - and so is
  a save that would bring all copies together over it (`message` says to discard a snapshot or raise the limit).
- A read of a clipboard whose owner does not answer: [When the clipboard cannot be read](#when-the-clipboard-cannot-be-read). A save that fails keeps any earlier snapshot of that name intact.
- The copy holds whatever was on the clipboard, which can be a password: [Secrets in a snapshot](#secrets-in-a-snapshot).

## RestoreClipboard

Puts a saved copy back on the clipboard, replacing whatever is there, format by format in the order they were originally offered. The copy is kept, so it can be restored again.

**In:** snapshotName

**Out:** nothing

**Example.** The step that uses the clipboard is over; the user's own content comes back:

```csharp
clipboard.RestoreClipboard("before", out string message);
// the user's screenshot is on the clipboard again; the copy is still kept
clipboard.DiscardSnapshot("before", out _);
```

**Limits**

- The name is not empty and at most 64 characters. When there is no copy with this name, the
  result is `false` ("There is no snapshot named ..."), and the clipboard is untouched.
- A snapshot holds a file list like any other format, with its Copy/Move effect, so restoring
  brings back what the user had copied, as a paste that copies or moves (see [File lists](FileLists.md)).
- Restoring replaces the clipboard's contents: content that another program had copied in the
  meantime is gone. The [history](History.md) does not record the restore itself.
- Content that asked to stay out of clipboard history comes back with its marker. If the marker
  cannot be put back, nothing is: the clipboard is left empty and the method returns `false`
  (see [Secrets in a snapshot](#secrets-in-a-snapshot)).
- A snapshot is memory only: it does not survive the automation ending.
- The write is limited like every write: [When the clipboard cannot be read](#when-the-clipboard-cannot-be-read).

## HasSnapshot

Whether a copy with this name is being kept.

**In:** snapshotName

**Out:** exists

**Example.** The automation reuses a name and does not want to overwrite an old copy:

```csharp
clipboard.HasSnapshot("before", out bool exists, out string message);
if (!exists) clipboard.SaveClipboard("before", out message);
```

A missing copy is a success with `exists` = `false`. `false` with a message means that the name
is not a valid one (not empty, at most 64 characters), or that the component is disposed.

## DiscardSnapshot

Discards a saved copy, overwriting its bytes in memory.

**In:** snapshotName

**Out:** nothing

**Example.** The copy is no longer needed as soon as it has been restored:

```csharp
clipboard.RestoreClipboard("before", out _);
clipboard.DiscardSnapshot("before", out _);
```

**Limits**

- When there is no copy with this name, the result is `false` - that is how you tell that a name was never saved.
- The copied **bytes** are overwritten. What a wipe does not reach, and what to do about a
  password in a copy: [Secrets in a snapshot](#secrets-in-a-snapshot).

## ClearSnapshots

Discards every saved copy, overwriting their bytes in memory.

**In:** nothing

**Out:** nothing

**Example.** The end of the process wipes all copies at once, also the copies of other steps:

```csharp
clipboard.ClearSnapshots(out _);
```

**Limits**

- A copy that another step of the automation still wants is gone too: discard copies by name
  while a step still needs its own. The result also is `true` when there were none.
- The copied **bytes** are overwritten. So is disposing the component, for all copies at once:
  [Secrets in a snapshot](#secrets-in-a-snapshot).

## GetSnapshotInfoJson

Describes a copy as JSON: its formats and sizes, and anything that was left out when it was saved, and why.

**In:** snapshotName

**Out:** infoJson

**Example.** Before a copy is restored, the automation logs what it is about to put back:

```csharp
clipboard.GetSnapshotInfoJson("before", out string json, out _);
// {"name":"before","capturedUtc":"2026-09-19T12:30:13.19Z","formatCount":5,"totalBytes":133,"complete":true,
//  "formats":[{"id":13,"name":"CF_UNICODETEXT","bytes":62},{"id":50066,"name":"Lazy Custom","bytes":5}, ...],
//  "skipped":[{"id":49161,"name":"DataObject","reason":"It describes ... live OLE data object ...","loss":false}]}
```

**Limits**

- `complete` is `false` only when something on the clipboard could not be copied **and will not
  come back** (`"loss": true` in `skipped`). What was left out with no loss is gone once the copy
  is saved anyway. The kinds of format: [What is, and is not, copied](#what-is-and-is-not-copied).
- When there is no copy with this name, the result is `false`.
- The format names come from the program that copied: in a `message` their control characters are
  written as `\u000A` and a name is cut at 80 characters; the JSON has the whole name.
- `totalBytes` is the data only; the names of the formats count towards
  [`MaximumClipboardMegabytes`](Properties.md#maximumclipboardmegabytes) as well.

## ListSnapshotsJson

Lists the copies, oldest first, as JSON.

**In:** nothing

**Out:** snapshotsJson

**Example.** At the end of a run, the automation checks that no copy was forgotten:

```csharp
clipboard.ListSnapshotsJson(out string json, out _);   // [{"name":"before","capturedUtc":"...","formatCount":5,"totalBytes":133,"complete":true}]
```

The list has each copy's name, time, format count and size, without the format detail; `[]` when
there are none. The bytes of a copy whose name you save over are wiped, so its place in this list
is taken by the new copy.

## What is, and is not, copied

Everything the clipboard hands over as data is copied byte for byte: text in every encoding, HTML,
RTF, DIB and DIBV5 images, PNG, file lists, enhanced metafiles, and every registered
format. Formats registered by name are put back by name, because their numbers are not fixed.
**Verified against the real clipboard**, with a text, HTML, RTF, image, file-list and custom-format
clipboard: after save, destroy and restore, every copied format had identical bytes, in the same order.

Three things are deliberately left out:

| Left out | Why | A loss? |
|---|---|---|
| `CF_BITMAP`, `CF_PALETTE`, `CF_METAFILEPICT` | They hold GDI handles, not data. Windows rebuilds them from the DIB or metafile that is copied. | No, when that source format is present. |
| `DataObject`, `Ole Private Data`, `OleClipboardPersistOnFlush` | OLE bookkeeping that points at the copying application's live object, which is stale once the clipboard changes. The data itself is copied as its real formats. | No. |
| Any other GDI-object format, a private format (0x200 to 0x2FF), a format the owner would not render, or a format with no readable data (size 0) | Cannot be copied. | **Yes.** |

To refuse rather than carry on when something would be lost:

```csharp
if (!clipboard.SaveClipboard("before", out string message, requireCompleteCopy: true))
{
    // message names what would not come back; nothing was kept, and the clipboard is untouched
}
```

On the paste side, `requireCompleteRestore` does the same (see [PasteText](Paste.md#pastetext)).

## When the clipboard cannot be read

Applications that copy "lazily" produce their data only when it is asked for, so a save (and an
`AllFormats` history item, see [StartClipboardHistory](History.md#startclipboardhistory)) asks
them for it. If that program is already hung (it has not answered Windows for 5 seconds), the
read is refused at once: "The program that owns the clipboard does not answer. Try again." This
is also so when its data was ready. Setting or clearing the clipboard still work, and are a way out.

Every other read gives up after 20 seconds and reports it rather than hanging the automation; if another
program is holding the clipboard open you may see "the clipboard could not be opened; another
application is holding it" straight away. Either way the clipboard is left as it was.

- A read that was given up on blocks the next ones, by design: until the abandoned operation has
  finished (it finishes on its own if the owner ever answers), every other method of the component
  that touches the clipboard returns `false` ("an earlier clipboard operation that timed out is
  still running"). So it can never race a later one. While Windows waits for that owner, the
  component holds the clipboard open, so no other program can use it.
- A write that was given up on is taken back: the text, file list or snapshot is not put on the
  clipboard any more, and the clipboard is left empty. (A paste puts the original content back
  instead.) The [history](History.md) does not record this, and can miss a copy made in the very same moment.

## Secrets in a snapshot

A snapshot holds whatever was on the clipboard, which can be a password copied from a password manager.

- `DiscardSnapshot` and `ClearSnapshots` overwrite the copied bytes in memory. So does disposing the
  component, and so does saving over an existing name.
- Discard a snapshot as soon as you have restored it. There is no time limit: it stays until then.
- A snapshot also holds content that asked to stay out of clipboard history. Restoring it puts that marker back
  too; see [RestoreClipboard](#restoreclipboard).
- Restoring puts the content where every program in the session can read it.
