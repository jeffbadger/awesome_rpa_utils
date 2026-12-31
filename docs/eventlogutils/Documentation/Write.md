# Write

[Find a method](../../../CrossReference.md#eventlogutils-write) · [Exact signatures](../README.md#write) · [All pages](README.md)

Write an entry from your automation to a Windows event log.

**For both methods on this page**

- The input `message` is the text of the entry. The reason of a failure is in **`errorMessage`**: there is no output `message`.
- **`true` with text in `errorMessage` means that the entry was written, but its text was cut or changed.**
- The methods never throw.

**On this page:** [WriteEntry, WriteEntrySimple](#writeentry-writeentrysimple) · [Text that comes from data](#text-that-comes-from-data) · [Detect a truncated message](#detect-a-truncated-message)

## WriteEntry, WriteEntrySimple

- `WriteEntry`: Writes an entry with a level and an event ID, to the log of the source.
- `WriteEntrySimple`: Writes an entry with the level `Informational` and the event ID 0.

**In:** sourceName, message, and for `WriteEntry` also level, eventId

**Out:** errorMessage

| Result | `errorMessage` | Meaning |
|---|---|---|
| `true` | *(empty)* | The entry was written as you gave it. |
| `true` | *text* | The entry was written, but its text was cut, or NUL characters were replaced. |
| `false` | *text* | Nothing was written, and `errorMessage` says why. |

**Example.** The automation writes an entry when a batch is complete.

```csharp
// The source must already be registered - see CreateEventSourceSimple on the
// page Discovery. This does not require elevation itself, only the one-time
// source registration does.
evtLog.WriteEntrySimple("MyRpaBot", "Invoice batch 4821 processed successfully.", out string message);
```

With a level and an event ID, others can filter on the entry:

```csharp
evtLog.WriteEntry("MyRpaBot", "Invoice batch 4821 failed validation.",
    EventLogLevel.Error, eventId: 2001, out string message);
```

**Limits**

- **The source must exist.** These methods do not create it: call
  [`CreateEventSource`](Discovery.md#createeventsource-createeventsourcesimple) first.
- **A text longer than 31,000 characters is cut**, because Windows loses an entry that is too long. The result is still `true`, and
  `errorMessage` says so. See [Detect a truncated message](#detect-a-truncated-message).
- **Each NUL character is written as `U+FFFD`**, one character for one, because Windows would keep only the text before a NUL. The result is
  still `true`, and `errorMessage` says so.
- **Text from outside can look like more than one entry, and many users can read the log.** Remove line breaks from such text, and write no
  passwords or personal data. See [Text that comes from data](#text-that-comes-from-data).
- **Without administrator rights, a missing source gives no sure answer:** `errorMessage` then says that it may be missing. See
  [A source that is not found](Discovery.md#a-source-that-is-not-found).
- **Some sources need administrator rights to write to**, depending on the rights in the registry. `errorMessage` then says that access is
  denied.
- An empty `message` is refused.
- `WriteEntry`: `eventId` must be from 0 to 65535, and `level` must be a value of `EventLogLevel`. Otherwise nothing is written.
- `WriteEntry`: **`Critical` is written as an error**, and `LogAlways` and `Verbose` are written as information, because the method that
  writes has no such levels. So a later search with the level `Critical` does not find the entry.
- `WriteEntry`: `SuccessAudit` and `FailureAudit` only mark an entry in the log of your source. They do not write to the Security log, and
  are no proof of a real sign-in or access.

## Text that comes from data

The text is written as you give it, with its line breaks. Text from a web page, a file or a user can so look like more than one entry, or
like a message of another program. Remove line breaks from such text first, and do not write passwords or personal data: many users can read the
Application log.

Windows also changes some text:

- **A NUL character is written as `U+FFFD`** (the replacement character, `�`). Windows keeps only the text before a NUL, so each NUL becomes one `U+FFFD`, the length stays the same, and the method returns `true` with an `errorMessage` that says so. Remove NUL characters first if you do not want the replacement.
- **`%%` and a number**, such as `%%1234`, is shown as a system text of Windows with that number.
- `%1` and line breaks stay as they are.

## Detect a truncated message

A text can have 31,000 characters. A longer one is cut. Windows itself takes a few hundred more, but above its limit
it loses the whole entry and reports no error. The cut does not split a surrogate pair, such as an emoji, so the text can be one
character shorter.

```csharp
// WriteEntry/WriteEntrySimple still succeed for an over-length message, but
// truncate it first - errorMessage reports the truncation even on success.
// errorMessage also reports a NUL that was replaced with U+FFFD, so a note
// does not always mean a cut: read its text to tell them apart.
bool wrote = evtLog.WriteEntrySimple("MyRpaBot", veryLongDiagnosticDump, out string errorMessage);
if (wrote && errorMessage != null)
{
    // A note - the entry was written, but the text was shortened, or a NUL was replaced.
}
```

`errorMessage` is empty (`null`) only when the text was written without a change.
