# Metadata

[Find a method](../../../CrossReference.md#filewatchutils-metadata) · [Exact signatures](../README.md#metadata) · [All pages](README.md)

Read the size and the dates of a file, or list the files of a folder.

**For every method on this page**

- The methods never throw.
- Times are in UTC, as ISO 8601 text.
- On Windows, a path that a normal Windows path cannot say, such as `job.csv.`, is refused. See
  [Names that a normal Windows path cannot say](Actions.md#names-that-a-normal-windows-path-cannot-say). A
  [path that names a pipe](Actions.md#a-path-that-names-a-pipe) is refused too.

**On this page:** [TryGetFileMetadata](#trygetfilemetadata) · [GetFileMetadataJson](#getfilemetadatajson) · [GetDirectoryListingJson](#getdirectorylistingjson)

## TryGetFileMetadata

Gives the size and the times of a file as separate values.

**In:** path

**Out:** sizeBytes, lastWriteUtcIso8601, createdUtcIso8601

**Example.** The automation does not process an empty file.

```csharp
bool ok = fw.TryGetFileMetadata(path, out long sizeBytes, out string lastWriteUtcIso8601, out string createdUtcIso8601, out string message);
if (ok && sizeBytes == 0)
{
    // The file is empty.
}
```

It works only for a file. For a folder, use `GetFileMetadataJson`.

## GetFileMetadataJson

Gives the data of a file or a folder as a JSON object, also `IsDirectory` and `Extension`, which `TryGetFileMetadata` does not give.

**In:** path

**Out:** json. For a folder, `SizeBytes` is 0 and `Extension` is empty.

**Example.** The automation reads all data of one file.

```csharp
bool ok = fw.GetFileMetadataJson(path, out string json, out string message);

// json is one object, shaped like the ones of GetDirectoryListingJson.
```

## GetDirectoryListingJson

Lists the files of a folder that match a pattern, as a JSON array with the data of each file.

**In:** directoryPath, searchPattern, includeSubdirectories. An empty `searchPattern` means all files.

**Out:** json. It is `[]` when nothing matches.

**Example.** After [`WaitForFileMatchingPattern`](Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple) found a match, the automation lists
all matches to choose from them.

```csharp
bool complete = fw.GetDirectoryListingJson(
    directoryPath: @"C:\Inbox",
    searchPattern: "*.csv",
    includeSubdirectories: false,
    out string json,
    out string message);

// json is a JSON array of objects shaped like:
// { "FullPath": "...", "Name": "...", "Extension": ".csv",
//   "SizeBytes": 1024, "IsDirectory": false,
//   "CreatedUtcIso8601": "...", "LastWriteUtcIso8601": "..." }
```

**Limits**

- **At most 100,000 files** (`FileWatchUtils.MaxListingResults`), and at most that number of subfolders is searched. If there are more, the result is
  **`false`, with the first 100,000 files in `json`**, and `message` says that the listing is truncated. When there are too many subfolders, `json` has the
  files of the ones that were searched. Use a narrower pattern, or list the subfolders one at a time. After any other error, `json` is empty.
- **`true` does not always mean that the list is complete.** A subfolder that cannot be read, or that is deleted during the search, is skipped without a
  message. A missing or unreadable top folder is an error.
- **Links to folders are not entered.** With `includeSubdirectories` = `true`, a subfolder that is a symbolic link or a junction is skipped, so a loop of
  links made by a producer cannot make the search run without end. A linked folder in the folder part of the pattern (`a` in `a\*.csv`) is not entered
  either, also with `includeSubdirectories` = `false`: pass the linked folder as `directoryPath`. Linked files are listed.
- **`.claiming` files are hidden.** The locks and temporary files of `ClaimFile` are not listed, unless the pattern itself ends in `.claiming`.
- **File names are untrusted text.** Whoever can write to the folder chooses them. They are escaped as JSON. A name that you read from the JSON is exact:
  clean it before you write it to a log or put it in a command.
- On Windows, the listing gives a file such as `job.csv.` its own size and dates, also a file in a subfolder such as `sub.`. The other methods refuse such a
  path: use the `\\?\` form of its `FullPath` to act on it.
