# Watch

[Find a method](../../../CrossReference.md#filewatchutils-watch) · [Exact signatures](../README.md#watch) · [All pages](README.md)

Hear from Windows that something changed in a folder: wait for it, or get events while the automation does other work.

**Which one?** `WatchForChange` holds the calling thread for the whole wait, and gives one change. `StartWatching` returns at once, and reports each
change with an [event](Events.md), until `StopWatching`.

**For every method on this page**

- The methods never throw.
- The folder must already exist.
- On Windows, a folder that a normal Windows path cannot say, such as `C:\Inbox\sub.`, is refused. See
  [Names that a normal Windows path cannot say](Actions.md#names-that-a-normal-windows-path-cannot-say). A
  [path that names a pipe](Actions.md#a-path-that-names-a-pipe) is refused too.

**On this page:** [WatchForChange, WatchForChangeSimple](#watchforchange-watchforchangesimple) · [StartWatching](#startwatching) · [StopWatching](#stopwatching) · [IsWatching](#iswatching)

## WatchForChange, WatchForChangeSimple

- `WatchForChange`: Waits until something in a folder is created, renamed, changed or deleted, or the time is over. Windows reports the change, so
  the method does not look again and again.
- `WatchForChangeSimple`: Does the same, without `timedOut`.

**In:** directoryPath, filter, changeKindsFilter, includeSubdirectories, timeoutMs

- `filter`: a pattern such as `*.csv`. Empty means all files.
- `changeKindsFilter`: names from `Created`, `Renamed`, `Changed` and `Deleted`, with commas between them. Empty means all kinds.

**Out:** changedPath, detectedKind, timedOut (only `WatchForChange`)

**Example.** The automation waits for any change, and looks which kind it was.

```csharp
bool result = fw.WatchForChange(
    @"C:\Watched", null, null, false, 30000,
    out string changedPath, out FileChangeKind detectedKind, out bool timedOut, out string message);

if (result)
{
    switch (detectedKind)
    {
        case FileChangeKind.Created: /* new file appeared */ break;
        case FileChangeKind.Deleted: /* file removed */ break;
        case FileChangeKind.Changed: /* content or last-write time changed */ break;
        case FileChangeKind.Renamed: /* file renamed */ break;
    }
}
```

Wait only for a new file:

```csharp
bool result = fw.WatchForChangeSimple(
    directoryPath: @"C:\Inbox",
    filter: "*.csv",
    changeKindsFilter: "Created",
    includeSubdirectories: false,
    timeoutMs: 60000,
    out string changedPath,
    out FileChangeKind detectedKind,
    out string message);
```

Wait only for a deletion:

```csharp
// changeKindsFilter is a comma-separated list of FileChangeKind names -
// a Created or Changed event during the wait is ignored; only a matching
// Deleted event (or the timeout) ends the wait.
fw.WatchForChangeSimple(@"C:\Processing", null, "Deleted", false, 60000, out _, out _, out string message);
```

Watch a folder with all its subfolders:

```csharp
fw.WatchForChangeSimple(@"C:\Archive", "*.pdf", null, includeSubdirectories: true, timeoutMs: 300000, out string changedPath, out FileChangeKind kind, out string message);
```

**Limits**

- `WatchForChange`: **`false` also when the time is over:** then `timedOut` is `true`. `false` with `timedOut` = `false` is an error.
- `WatchForChangeSimple`: **`false` also when the time is over,** and it has no `timedOut`: then `message` is empty. After an error, `message` has
  text.
- **Use `detectedKind` only after `true`.** After `false` it is `Created`, and that means nothing.
- **Only changes during the call count.** A file that is already there does not end the wait, and a change between two calls is lost. Use
  [`StartWatching`](#startwatching) to hear every change.
- **`changedPath` is untrusted text.** Whoever can write to the folder chooses the name. It is exact, so that other calls can use it: clean it before
  you write it to a log or put it in a command. It can also be a folder.
- **`.claiming` files are hidden.** The lock and temporary files of `ClaimFile` do not end the wait, unless `filter` itself ends in `.claiming`. A
  rename from such a name counts as `Created`, and a rename to one as `Deleted`.
- On Windows, a change of only an attribute or the creation time does not end the wait. The event [`Changed`](Events.md#changed) does come for it.
- `filter` is not the same mechanism as the `searchPattern` of
  [`WaitForFileMatchingPattern`](Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple): in special cases, the two can match different
  files.
- The folder must already exist. A negative `timeoutMs` and an unknown name in `changeKindsFilter` are refused.

## StartWatching

Starts to watch a folder in the background, and returns at once.

**In:** directoryPath, filter, includeSubdirectories. An empty `filter` means all files.

**Out:** –

There is no `changeKindsFilter` here: subscribe only to the events that you need. An event without a subscriber never comes.

**Example.** The automation logs each new file while it does other work.

```csharp
fw.Created += (sender, e) => Logger.Info($"New file: {e.FullPath}");

bool started = fw.StartWatching(@"C:\Inbox", "*.csv", includeSubdirectories: false, out string message);
if (!started)
    Logger.Error("Could not start watching: " + message);

// ... the automation goes on to do other work immediately - StartWatching
// did not block waiting for anything ...

fw.StopWatching(out _);
```

Several kinds of change:

```csharp
fw.Created += (sender, e) => Logger.Info($"Created: {e.FullPath}");
fw.Deleted += (sender, e) => Logger.Info($"Deleted: {e.FullPath}");
fw.Renamed += (sender, e) => Logger.Info($"Renamed: {e.OldFullPath} -> {e.FullPath}");
// Changed is left unwired - the automation doesn't care about content edits here.

fw.StartWatching(@"C:\Processing", null, includeSubdirectories: true, out _);
```

`FullPath` has a name that another program chose. Clean it before it goes into a real log: see [Events](Events.md).

**Limits**

- **The events come on a background thread,** not on the thread that called `StartWatching`. Read [the rules for all events](Events.md) before you
  write a handler.
- **One watch for each component.** It fails when a watch already runs: call `StopWatching` first.
- **The watch can stop by itself** when Windows reports an error. Then [`WatchError`](Events.md#watcherror) comes, and no other event until you start
  again.
- **`.claiming` files are hidden.** The lock and temporary files of `ClaimFile` raise no events, unless `filter` itself ends in `.claiming`.
- **A disposed component is final.** After `Dispose`, `StartWatching` fails, because nothing could stop the new watch. Make a new `FileWatchUtils`.
- The watch is a live resource that stays between calls. Call `StopWatching` when you are done. `Dispose` also stops it, if you forget.
- `filter` is not the same mechanism as the `searchPattern` of
  [`WaitForFileMatchingPattern`](Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple): in special cases, the two can match different
  files.
- The folder must already exist.

## StopWatching

Stops the watch in the background.

**In:** –

**Out:** –

**Example.** The automation stops the watch at the end of its work.

```csharp
if (!fw.StopWatching(out string message))
    Logger.Info("Nothing to stop: " + message);
```

**Limits**

- **It fails when no watch runs.** This is also so after a [`WatchError`](Events.md#watcherror), because the watch has stopped by then.
- After it, you can start again with `StartWatching`, but not after `Dispose`.

## IsWatching

Tells if a watch in the background runs now.

**In:** –

**Out:** returns `true` while a watch runs. It has no `message`, because nothing can fail. After a [`WatchError`](Events.md#watcherror) it is
`false`.

**Example.** The automation starts the watch again when it does not run any more.

```csharp
if (!fw.IsWatching())
{
    if (!fw.StartWatching(@"C:\Inbox", "*.csv", includeSubdirectories: false, out string message))
        Logger.Error("Could not start watching: " + message);
}
```
