# Wait

[Find a method](../../../CrossReference.md#eventlogutils-wait) · [Exact signatures](../README.md#wait) · [All pages](README.md)

Wait until another program writes a new entry to a log.

> [!WARNING]
> **Only entries that are written after the call started count.** The other program must not write its entry before the call.

**For both methods on this page**

- `true` means that a new entry matched in time. The methods never throw.
- **`false` means that the time ran out, or that an error ended the wait.** Only `timedOut` tells them apart, so `WaitForEntrySimple` cannot
  always tell.

**On this page:** [WaitForEntry, WaitForEntrySimple](#waitforentry-waitforentrysimple)

## WaitForEntry, WaitForEntrySimple

- `WaitForEntry`: Looks at a log again and again, until a new entry matches the filters or the time runs out. It gives the entry.
- `WaitForEntrySimple`: Does the same, without `timedOut` and without the entry.

**In:** logName, sourceFilter, levelFilter, eventIdFilter, messageContains, timeoutMs, pollIntervalMs. See
[How the filters work](Query.md#how-the-filters-work).

**Out:** timedOut, timeCreatedIso8601 (in UTC), eventId, entryMessage (only `WaitForEntry`)

| Result | `timedOut` | `message` | Meaning |
|---|---|---|---|
| `true` | `false` | *(empty)* or *text* | A new entry matched. Text: some entries of the last search could not be read or checked. |
| `false` | `true` | *(empty)* or *text* | The time ran out. Text: some entries could not be read or checked, or not all new entries were checked, so a match can be missed. |
| `false` | `false` | *text* | An error ended the wait, and `message` says why. |

**Example.** The automation starts an action in another program, and waits for the entry that this program writes at the end.

```csharp
// Only entries created after the call to WaitForEntry started are eligible - a
// pre-existing matching entry from before the wait began will not satisfy it.
// So the other process must not write its entry before the call.
TriggerTheOtherProcess();

bool found = evtLog.WaitForEntry(
    logName: "Application",
    sourceFilter: "OtherApp",
    levelFilter: null,               // any level
    eventIdFilter: 4500,
    messageContains: null,
    timeoutMs: 30000,
    pollIntervalMs: 500,
    out bool timedOut, out string timeCreated, out int eventId,
    out string entryMessage, out string message);

if (found)
{
    // Event 4500 showed up in time.
}
else if (timedOut)
{
    // Didn't show up within 30 seconds.
}
else
{
    // A real failure aborted the wait early - check `message`.
}
```

When only the result matters:

```csharp
bool ok = evtLog.WaitForEntrySimple("System", "Service Control Manager", "Error",
    0, null, 60000, 1000, out string message);
```

**Limits**

- `WaitForEntry`: **`timedOut` says if the time ran out.** `false` with `timedOut` = `false` is an error.
- `WaitForEntrySimple`: **It has no `timedOut`.** `false` with an empty `message` is a time-out. `false` with text can be an error or a
  time-out. Use `WaitForEntry` when you must know.
- **The source name is not proof.** Another program can write an entry with the same source. Do not let the wait be the only check before
  an important step, such as a payment or a deletion. Check the result of the action too, for example the file or the record that the
  program made.
- **The time-out:** the method looks one last time when the time is up. So it can return about half a second after `timeoutMs`. One
  read by Windows cannot be stopped, so a very large log can add to that.
- **`pollIntervalMs`** can be longer than the time-out: the wait still ends in time. A value under 50 counts as 50.
- **`message` can also have text with `true` or a time-out.** It then says how many entries of the last search could not be read,
  or had no readable description for `messageContains`. See
  [Entries that cannot be read or checked](Query.md#entries-that-cannot-be-read-or-checked).
- **A time-out does not always prove that there was no match.** On a busy log with `messageContains`, the time can be up before all new
  entries were checked. `message` then says so. Another program that writes many entries can cause this. Filter on source and event id
  too, and use a short `pollIntervalMs`, such as 500: each search starts at the newest entry.
- **What counts as new:** an entry with a higher record number than the newest entry at the start of the call. The clock does not matter,
  so a clock that is set back hides nothing. When the log is cleared during the wait, each entry after that is new.
- An entry that another program writes in the first milliseconds of the call can count as old. An entry from just before the call can
  count as new, when Windows puts it in the log a moment later.
- **`ForwardedEvents`** is different, because its record numbers can come from other computers: there, the time of the entry decides. The time also decides
  when the newest entry at the start is from another computer or cannot be read. Do not wait on another log that gets entries both from this computer and from
  other ones. Then a clock that is changed during the wait can hide a new entry.
- The filters are strict, and a wrong value gives `false`. See [How the filters work](Query.md#how-the-filters-work).
- `timeoutMs` must be 0 or more. Otherwise the result is `false`, and it is not a time-out.
- **The Security log** needs administrator rights, or an account in the group "Event Log Readers". Otherwise the result is `false`, and
  `message` says so.
