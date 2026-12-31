# Push

[Find a method](../../../CrossReference.md#stackutils-push) · [Exact signatures](../README.md#push) · [All pages](README.md)

Use a single push for one item or a bulk method for a whole source. A malformed source, inaccessible path, missing input file or insufficient capacity leaves the stack unchanged.

Methods return `true` with a null `message` on success. Recoverable errors, including calls after `Dispose`, return `false` with a message and initialized outputs.

**On this page:** [PushText](#pushtext) · [PushJson](#pushjson) · [PushFileReference](#pushfilereference) · [PushJsonArray](#pushjsonarray) · [PushLines](#pushlines) · [PushFileReferences](#pushfilereferences) · [Searching for files](#searching-for-files) · [Windows input paths](#windows-input-paths)

## PushText

Pushes text.

**In:** value

**Out:** nothing

**Example.**

```csharp
stack.PushText(windowTitle, out string message);
```

**Limits**

- Empty text is allowed. A null value fails.
- Limit input sizes before pushing. Individual and combined lengths have no push limit. When .NET has no memory left, the call does throw: `OutOfMemoryException` is
  not a recoverable failure. The memory tests did not cover this method.

## PushJson

Validates and pushes any JSON value while preserving its raw text.

**In:** valueJson

**Out:** nothing

**Example.**

```csharp
stack.PushJson("{\"id\":42}", out string message);
```

**Limits**

- **A JSON error does not show the input.** `message` has the line and the byte
  of the error. Messages about files do show the path.
- JSON nested more than 64 levels deep fails validation.
- Limit input sizes before pushing. Individual and combined lengths have no push limit. When .NET has no memory left, the call does throw: `OutOfMemoryException` is
  not a recoverable failure. In the tests the stack was unchanged after it.

## PushFileReference

Pushes an existing file's normalized absolute path without copying or owning it.

**In:** filePath

**Out:** absolutePath

**Example.**

```csharp
stack.PushFileReference(filePath, out string absolutePath, out string message);
```

**Limits**

- A link you name explicitly is accepted.
- **File references are non-owning.** Existence is checked when pushed, but a
  file may later disappear, or be replaced by another file or by a link. When
  others can write to the folder, check the file again before you open, move, or
  delete it. Files are never copied, moved, or deleted by the stack.
- **Network paths are accepted.** For a path such as `\\server\share\file.pdf`,
  Windows signs in to that server with the account of the automation, also when
  the method returns `False` (even for a missing file). Use only servers that you trust, and do not build
  the path from outside data. This was seen on one machine with a local account.
  A company domain can be different.
- See [Windows input paths](#windows-input-paths) for rejected names, pipes and message escaping.
- Limit input sizes before pushing. Individual and combined lengths have no push limit. When .NET has no memory left, the call does throw: `OutOfMemoryException` is
  not a recoverable failure. The memory tests did not cover this method.

## PushJsonArray

Pushes every array element in array order as a JSON item.

**In:** jsonArray

**Out:** pushedCount

**Example.**

```csharp
stack.PushJsonArray(responseJson, out int pushed, out string message);
```

**Limits**

- The top-level value must be an array.
- **A JSON error does not show the input.** `message` has the line and the byte
  of the error. Messages about files do show the path.
- JSON nested more than 64 levels deep fails validation.
- **Ordinary stack ordering applies.** Bulk input `[A,B,C]` pushes in that
  order, so `C` pops first. Duplicate values are allowed.
- **Bulk operations are atomic.** Every input is prepared and capacity is
  confirmed before mutation. Malformed input or insufficient capacity leaves
  the stack unchanged.
- Limit input sizes before pushing. Individual and combined lengths have no push limit. When .NET has no memory left, the call does throw: `OutOfMemoryException` is
  not a recoverable failure. In the tests the stack was unchanged after it.

## PushLines

Pushes every non-empty line in source order.

**In:** text

**Out:** pushedCount

**Example.**

```csharp
stack.PushLines("A\r\n\nB", out int pushed, out string message);
```

**Limits**

- A null input fails. CR and LF separate lines. Empty lines are skipped, but spaces are preserved. Here `B` pops first.
- **Ordinary stack ordering applies.** Bulk input `[A,B,C]` pushes in that
  order, so `C` pops first. Duplicate values are allowed.
- **Bulk operations are atomic.** Every input is prepared and capacity is
  confirmed before mutation. Malformed input or insufficient capacity leaves
  the stack unchanged.
- Limit input sizes before pushing. Individual and combined lengths have no push limit. When .NET has no memory left, the call does throw: `OutOfMemoryException` is
  not a recoverable failure. In the tests the stack was unchanged after it.

## PushFileReferences

Pushes matching absolute paths in ordinal order, including subfolders when `recursive` is `true`.

**In:** directoryPath, searchPattern, recursive

**Out:** pushedCount

**Example.**

```csharp
stack.PushFileReferences(downloadFolder, "*.pdf", false, out int pushed, out string message);
```

**Limits**

- Read [Searching for files](#searching-for-files) for pattern rules, skipped entries, cloud files and unreadable folders.
- **File references are non-owning.** Existence is checked when pushed, but a
  file may later disappear, or be replaced by another file or by a link. When
  others can write to the folder, check the file again before you open, move, or
  delete it. Files are never copied, moved, or deleted by the stack.
- **Network paths are accepted.** For a path such as `\\server\share\file.pdf`,
  Windows signs in to that server with the account of the automation, also when
  the method returns `False` (even for a missing file). Use only servers that you trust, and do not build
  the path from outside data. This was seen on one machine with a local account.
  A company domain can be different.
- See [Windows input paths](#windows-input-paths) for rejected names, pipes and message escaping.
- **Ordinary stack ordering applies.** Bulk input `[A,B,C]` pushes in that
  order, so `C` pops first. Duplicate values are allowed.
- **Bulk operations are atomic.** Every input is prepared and capacity is
  confirmed before mutation. Malformed input or insufficient capacity leaves
  the stack unchanged.
- Limit input sizes before pushing. Individual and combined lengths have no push limit. When .NET has no memory left, the call does throw: `OutOfMemoryException` is
  not a recoverable failure. The memory tests did not cover this method.

## Searching for files

- `searchPattern` is a file name pattern such as `*.pdf`. A pattern with `/`,
  `\`, or a drive such as `C:` returns `False`. Put the directory in
  `directoryPath`.
- Symbolic links and junctions below `directoryPath`, to files and to
  directories, are skipped. `directoryPath` itself can be a link.
  A disk that is mounted in a folder counts as a link too. To search it,
  use a folder on that disk as `directoryPath`. A recursive search of a whole
  disk usually fails, because Windows keeps the unreadable folder
  `System Volume Information` in its root.
- "Online only" cloud files are returned, and the search does not download
  them. This was tested with the Windows driver that OneDrive uses, but not
  with OneDrive itself. Deduplicated files were not tested.
- On Windows, a name that ends in a dot or a space, or that Windows reads as a
  device (such as `NUL`), is skipped: a normal path to it opens something else.
  A `directoryPath` that starts with `\\?\` gives these names.
- Skipped entries are not reported: `message` stays null.
- A subdirectory that cannot be read makes the whole call return `False`.
- To search `sub\*.pdf`, put `sub` in the directory: `PushFileReferences(downloadFolder + "\\sub", "*.pdf", ...)`.
- To push one link on purpose, use `PushFileReference`.

## Windows input paths

On Windows, `PushFileReference` and `PushFileReferences` return `False`
for ordinary input paths ending in a dot or space, streams like `job.txt:stream`
and devices like `NUL`. Remove trailing dots or spaces and stream suffixes.
`sub.\job.txt` and `drop.\` also fail. Navigation with `.` and `..` still works.
A space at the end of an intermediate folder name stays part of the name.
For example, `sub \nested` and `sub\nested` refer to different folders.
Use the exact `\\?\` prefix for literal names.
A named pipe, such as `\\.\pipe\name` or `\\server\pipe\name`, is not a file:
it returns `False` in each form, also with `\\?\`.
Messages show controls and text-direction marks as `\uXXXX`. User names remain
visible. Escaping leaves `absolutePath` and stored values unchanged.
