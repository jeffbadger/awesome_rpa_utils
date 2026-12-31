# Events

[Find an event](../../../CrossReference.md#filewatchutils-events) · [Exact types](../README.md#events) · [All pages](README.md)

Hear at once what changes in a folder, while the automation does other work.

> [!WARNING]
> **Every event is raised on a background thread** (of the thread pool), not on the thread that called `StartWatching`. A handler must not assume that
> it runs in step with the rest of the automation.

**For every event on this page**

- Events come only while a watch of [`StartWatching`](Watch.md#startwatching) runs. Subscribe before you start it.
- Subscribe only to the events that you need. An event without a subscriber never comes, so there is no setting for the kinds.
- **An error in a handler is contained.** It cannot stop the program, and the other subscribers of the event still run, also the ones that were added
  later.
- **You do not see that error.** It is written only with `System.Diagnostics.Debug.WriteLine`. There is no `message` for it, because `StartWatching`
  has returned long before, and [`WatchError`](#watcherror) does not come for it. So catch errors in your handler yourself.
- **Paths are untrusted text.** Whoever can write to the folder chooses the names. `FullPath` and `OldFullPath` are exact, so that other calls can use
  them. A name can hold new lines or escape characters: clean it before it goes into a log or a command.

**On this page:** [Created](#created) · [Changed](#changed) · [Deleted](#deleted) · [Renamed](#renamed) · [WatchError](#watcherror)

In the examples, `Logger` stands for your own log, and `Clean` for your own method that removes control characters from a text.

## Created

A file or a folder was created. Raised on a background thread.

**Data:** FullPath, Kind (always `Created`)

**Example.** The automation logs each new file.

```csharp
fw.Created += (sender, e) => Logger.Info("New file: " + Clean(e.FullPath));

fw.StartWatching(@"C:\Inbox", "*.csv", includeSubdirectories: false, out string message);
```

**Limits**

- It is raised on a background thread, not on the automation's own thread.
- **`FullPath` is untrusted text.** Clean it before it goes into a log or a command.
- **The file is possibly not complete yet.** Use [`WaitForFileStable`](Wait.md#waitforfilestable-waitforfilestablesimple) before you open it.
- **`.claiming` files raise no event,** unless the filter itself ends in `.claiming`. A rename from such a name to another name comes as `Created`, not
  as `Renamed`.

## Changed

The content, an attribute or a time of a file or a folder changed. Raised on a background thread.

**Data:** FullPath, Kind (always `Changed`)

**Example.** The automation notes that a settings file was changed.

```csharp
fw.Changed += (sender, e) => Logger.Info("Changed: " + Clean(e.FullPath));

fw.StartWatching(@"C:\Settings", "*.json", includeSubdirectories: false, out string message);
```

**Limits**

- It is raised on a background thread, not on the automation's own thread.
- **`FullPath` is untrusted text.** Clean it before it goes into a log or a command.
- **It also comes when only an attribute or the creation time changed,** so it does not prove that the content is different. The watch asks Windows for
  `LastWrite`, `FileName`, `DirectoryName`, `Attributes`, `Size` and `CreationTime`. That is more than the default of `FileSystemWatcher`
  (`LastWrite`, `FileName`, `DirectoryName`).
- `.claiming` files raise no event, unless the filter itself ends in `.claiming`.

## Deleted

A file or a folder was deleted. Raised on a background thread.

**Data:** FullPath, Kind (always `Deleted`)

**Example.** The automation logs each file that goes away.

```csharp
fw.Deleted += (sender, e) => Logger.Info("Deleted: " + Clean(e.FullPath));

fw.StartWatching(@"C:\Processing", null, includeSubdirectories: true, out string message);
```

**Limits**

- It is raised on a background thread, not on the automation's own thread.
- **`FullPath` is untrusted text.** Clean it before it goes into a log or a command.
- **`.claiming` files raise no event,** unless the filter itself ends in `.claiming`. A rename to such a name comes as `Deleted` for the old name, not as
  `Renamed`.

## Renamed

A file or a folder got another name. Raised on a background thread.

**Data:** FullPath (the new path), OldFullPath (the path before)

**Example.** The automation logs both names.

```csharp
fw.Renamed += (sender, e) => Logger.Info("Renamed: " + Clean(e.OldFullPath) + " -> " + Clean(e.FullPath));

fw.StartWatching(@"C:\Processing", null, includeSubdirectories: true, out string message);
```

**Limits**

- It is raised on a background thread, not on the automation's own thread.
- **`FullPath` and `OldFullPath` are untrusted text.** Clean them before they go into a log or a command.
- **A rename from or to a `.claiming` name is not a `Renamed`,** unless the filter itself ends in `.claiming`. From such a name it comes as
  [`Created`](#created), and to such a name as [`Deleted`](#deleted). Between two such names nothing comes.

## WatchError

The watch itself failed, for example because Windows had more changes to report than its buffer can hold. Raised on a background thread.

**Data:** Message. Control characters, line separators and text-direction characters in it are written as `\uXXXX`.

**Example.** The automation starts the watch again.

```csharp
fw.WatchError += (sender, e) =>
{
    Logger.Error("Watch failed: " + e.Message);
    if (!fw.StartWatching(@"C:\Inbox", "*.csv", includeSubdirectories: false, out string message)) // restart
        Logger.Error("Could not start watching again: " + message);
};
```

**Limits**

- It is raised on a background thread, not on the automation's own thread.
- **The watch has already stopped when this event comes.** No other event comes until you call `StartWatching` again. What changes before that is not
  reported: look at the folder yourself, for example with [`GetDirectoryListingJson`](Metadata.md#getdirectorylistingjson).
- **It does not come for an error in your own handler** of `Created`, `Changed`, `Deleted` or `Renamed`. It does not replace error handling in them. A
  failure of the watch itself is a different and rarer problem than a mistake in a handler.
- A late error of an old watch, one that you already stopped or replaced, is ignored. It cannot stop the new watch or report a wrong error for it.
