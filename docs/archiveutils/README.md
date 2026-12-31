# ArchiveAutomation

A Pega Robot Studio-ready component (`ArchiveUtils`) for handling ZIP
archives when intake arrives as ZIP files. Like every component in this
suite, it honors the never-throws contract: invalid input and runtime
failures return `False` with a descriptive message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `ArchiveAutomation`
- Assembly: `ArchiveAutomation`

See the [Documentation](Documentation/README.md) folder for real-world usage
examples of every method.

**The security validation is the actual value of this component over
calling `System.IO.Compression` directly.** Verified empirically during
design: .NET's per-entry extraction API does **not** block
zip-slip/path-traversal attempts (only `ZipFile.ExtractToDirectory` does) —
every extraction method in this component routes through a shared safety
guard before writing a single byte. .NET also performs **zero automatic CRC validation on read** — a
corrupted entry otherwise reads back silently with no error — so
`ValidateArchiveCrc`/`Json` compute CRC-32 independently (hand-rolled, no
new dependency) rather than trusting the archive's own declared checksum.

Most methods use the cross-platform BCL
(`System.IO.Compression`, `System.IO`) — the `-windows`
target framework is kept only for suite consistency. The one exception is
internal: on Windows, the extraction methods read the identity of a file
(`GetFileInformationByHandle`) to find two entries that reach one file.
The password methods and the checks for encrypted files before updates
depend on `ICSharpCode.SharpZipLib` (also cross-platform), the only
dependency in this component, added because `System.IO.Compression` cannot
write or read encrypted ZIP entries under any circumstance. Its `.Tests`
project gets real, full functional coverage on Linux (real archives, real
corrupted bytes, real path-traversal attempts, real password-protected
archives), not just guard-clause coverage.

## Types

### `ArchiveEntryInfo`
The JSON shape produced by `ListArchiveContentsJson`:
`FullName`, `Length`, `CompressedLength`, `CompressionRatio`,
`LastWriteUtcIso8601`, `Crc32`, `IsEncrypted`, `IsDirectory`.

`IsDirectory` reflects only entries actually present in the archive. Some ZIP
writers omit directory entries, and a directory that only the path of a file
implies is not listed.

`ValidateArchiveCrcJson` has another shape: see
[its section](Documentation/Validate.md#validatearchivecrcjson).

## Constructors

| Constructor | Description |
|---|---|
| `ArchiveUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `ArchiveUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Create & Publish

Examples and limits: [CreateArchive](Documentation/CreateExtract.md#createarchive)

| Method | Signature | Description |
|---|---|---|
| `CreateArchive` | `bool CreateArchive(string sourceDirectoryPath, string archivePath, bool overwrite, bool includeBaseDirectory, bool normalizeTimestamps, string normalizedTimestampUtcIso8601, out string message)` | Creates a ZIP archive from a directory, built to a temp file and published atomically only once complete - never a partially-written archive at the final path. |

### Create Encrypted

Examples and limits: [CreateEncryptedArchive](Documentation/CreateExtract.md#createencryptedarchive)

| Method | Signature | Description |
|---|---|---|
| `CreateEncryptedArchive` | `bool CreateEncryptedArchive(string sourceDirectoryPath, string archivePath, string password, bool overwrite, bool includeBaseDirectory, bool useLegacyZipCrypto, out string message)` | Creates a password-protected ZIP archive from a directory, via `ICSharpCode.SharpZipLib`. AES-256 by default; `useLegacyZipCrypto: true` opts into the older, weaker ZipCrypto scheme for compatibility with tools that can't read AES-encrypted zips. |

### Extract

Examples and limits: [Create and extract](Documentation/CreateExtract.md#extractarchive) · What is refused, and why: [Extraction safety](Documentation/ExtractionSafety.md)

| Method | Signature | Description |
|---|---|---|
| `ExtractArchive` | `bool ExtractArchive(string archivePath, string destinationDirectoryPath, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, bool preserveTimestamps, out string message)` | Extracts a ZIP archive to a directory. Scans declared entry sizes/ratios first and fails closed - extracting nothing - if either limit would be exceeded, and counts the bytes really written. `0` means the default limit (1 GiB, 100:1); a negative value (such as `-1`) means no limit. Also rejects an archive of more than 10,000 entries, or one that would create more than 10,000 files and folders. If it fails later, it removes every file and folder it created. |
| `ExtractArchive` | `bool ExtractArchive(string archivePath, string destinationDirectoryPath, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, int maxEntryCount, bool preserveTimestamps, out string message)` | Same, with the entry-count limit as an input. `0` means the default of 10,000; a negative value means no limit. |
| `ExtractArchiveSimple` | `bool ExtractArchiveSimple(string archivePath, string destinationDirectoryPath, bool overwrite, out string message)` | Same, defaulting to a 1 GiB total-size limit, a 100:1 compression-ratio limit and a 10,000-entry limit. |

### Extract — Single File

Examples and limits: [Create and extract](Documentation/CreateExtract.md#extractsinglefile) · What is refused, and why: [Extraction safety](Documentation/ExtractionSafety.md)

| Method | Signature | Description |
|---|---|---|
| `ExtractSingleFile` | `bool ExtractSingleFile(string archivePath, string entryFullName, string destinationDirectoryPath, bool overwrite, long maxExpandedSizeBytes, double maxCompressionRatio, out string message)` | Extracts one entry by its exact name. Guarded against path traversal (the destination check is case-sensitive) - .NET's per-entry extraction API has no built-in protection. If it fails, an existing file keeps its old content. |
| `ExtractFirstMatchingFile` | `bool ExtractFirstMatchingFile(string archivePath, string entryNamePattern, string destinationDirectoryPath, bool overwrite, long maxExpandedSizeBytes, double maxCompressionRatio, out string matchedEntryName, out string message)` | Extracts the first entry matching a glob pattern (e.g. `"*.csv"`) instead of an exact name. Same guards as `ExtractSingleFile`. |

### Extract Encrypted

Examples and limits: [ExtractArchiveWithPassword](Documentation/CreateExtract.md#extractarchivewithpassword) · What is refused, and why: [Extraction safety](Documentation/ExtractionSafety.md)

| Method | Signature | Description |
|---|---|---|
| `ExtractArchiveWithPassword` | `bool ExtractArchiveWithPassword(string archivePath, string destinationDirectoryPath, string password, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, out string message)` | Extracts a password-protected ZIP archive, via `ICSharpCode.SharpZipLib`. The only extraction method able to open an encrypted entry; same zip-slip guard and declared-size/ratio pre-check as `ExtractArchive`; also fails if an entry's real size or CRC-32 does not match its header, and removes what it wrote when it fails. Also rejects an archive of more than 10,000 entries, or one that would create more than 10,000 files and folders. **Rejects an archive with a ZipCrypto entry** (see [its limits](Documentation/CreateExtract.md#extractarchivewithpassword)). |
| `ExtractArchiveWithPassword` | `bool ExtractArchiveWithPassword(string archivePath, string destinationDirectoryPath, string password, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, int maxEntryCount, out string message)` | Same, with the entry-count limit as an input. `0` means the default of 10,000; a negative value means no limit. Still rejects ZipCrypto. |
| `ExtractArchiveWithPassword` | `bool ExtractArchiveWithPassword(string archivePath, string destinationDirectoryPath, string password, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, bool allowLegacyZipCrypto, out string message)` | Same, but `allowLegacyZipCrypto: true` also extracts ZipCrypto entries, which are not protected against tampering. `false` is the same as the first method above. Uses the default limit of 10,000 entries. There is no overload with both `maxEntryCount` and `allowLegacyZipCrypto`: a ZipCrypto archive of more than 10,000 entries (or one that would create more than 10,000 files and folders) cannot be extracted with any of the three. |

### Inspect

Examples and limits: [Inspect](Documentation/Inspect.md)

| Method | Signature | Description |
|---|---|---|
| `ListArchiveContentsJson` | `bool ListArchiveContentsJson(string archivePath, out string json, out string message)` | Lists every entry as a JSON array, without extracting anything - the pre-flight method for inspecting `IsEncrypted`/`Crc32`/sizes before committing to extraction. |
| `TryGetArchiveMetadata` | `bool TryGetArchiveMetadata(string archivePath, out int entryCount, out long totalUncompressedBytes, out long totalCompressedBytes, out bool hasEncryptedEntries, out string message)` | Gets summary metadata: entry count, total declared sizes, and whether any entry is encrypted. |

### Validate

Examples and limits: [Validate](Documentation/Validate.md)

| Method | Signature | Description |
|---|---|---|
| `ValidateArchiveCrc` | `bool ValidateArchiveCrc(string archivePath, out bool allEntriesValid, out string message)` | Verifies every non-encrypted entry's actual content against its declared CRC-32. |
| `ValidateArchiveCrcJson` | `bool ValidateArchiveCrcJson(string archivePath, out string json, out string message)` | Same, reporting a JSON array with each entry's declared/computed CRC-32 and status (`"Valid"`, `"Mismatch"`, or `"SkippedEncrypted"`). |
| `HasEncryptedEntries` | `bool HasEncryptedEntries(string archivePath, out bool hasEncryptedEntries, out string message)` | Fast scan for any encrypted entry, stopping at the first one found. Detection only. |

### Diagnostic Bundles

Examples and limits: [Diagnostic bundles](Documentation/DiagnosticBundles.md)

| Method | Signature | Description |
|---|---|---|
| `CreateDiagnosticBundle` | `bool CreateDiagnosticBundle(string sourceFilePathsCsv, string outputArchivePath, bool overwrite, string manifestText, out string message)` | Zips a list of files into a diagnostic/failure bundle, with an optional `manifest.txt` entry (reserving `manifest.txt` and numbering any colliding source file when `manifestText` is given), published atomically like `CreateArchive`. |
| `CreateDiagnosticBundleSimple` | `bool CreateDiagnosticBundleSimple(string sourceFilePathsCsv, string outputDirectoryPath, out string createdArchivePath, out string message)` | Same, auto-naming the archive with a timestamp (`diagnostic-bundle-yyyyMMdd-HHmmss.zip`) and returning its resolved path. |

### Update Existing Archive

Examples and limits: [Update and merge](Documentation/UpdateMerge.md)

| Method | Signature | Description |
|---|---|---|
| `AddOrReplaceFilesInArchive` | `bool AddOrReplaceFilesInArchive(string archivePath, string sourceFilePathsCsv, string entryNamesCsv, out string message)` | Adds files to an existing archive, replacing any existing entry that extracts to the same file (under the new name). `entryNamesCsv` is an optional parallel CSV giving each file's exact archive path/name; blank falls back to the file's own name at the archive root. Built on the same copy-then-atomically-publish discipline as `CreateArchive`. |
| `RemoveArchiveEntry` | `bool RemoveArchiveEntry(string archivePath, string entryFullName, out string message)` | Removes one named entry from an existing archive. |
| `RenameArchiveEntry` | `bool RenameArchiveEntry(string archivePath, string entryFullName, string newEntryName, out string message)` | Renames one entry in an existing archive, preserving its content and timestamp. Fails, without modifying the archive, if the target name is already taken or extracts to the same file as another entry (changing only the entry's own case still works). |

### Merge

Examples and limits: [MergeArchives](Documentation/UpdateMerge.md#mergearchives)

| Method | Signature | Description |
|---|---|---|
| `MergeArchives` | `bool MergeArchives(string firstArchivePath, string secondArchivePath, string outputArchivePath, bool overwrite, out string message)` | Builds a new archive from every entry in two existing archives, without modifying either input. File-entry collisions (using extraction's same-file rule) are disambiguated with a numeric suffix, the same convention `CreateDiagnosticBundle` uses; folder entries ending in `/` keep exact comparison. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method, and what
the extraction methods refuse is on the page [Extraction safety](Documentation/ExtractionSafety.md).

- **A named pipe is not a file or a folder.** On Windows, a path can name a
  pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`,
  and already the question if it exists can connect to that program. Archives,
  source files, source folders and destinations: a path that names a pipe is
  refused before anything is read or written. Each item of
  `sourceFilePathsCsv` counts too.
- **Never throws.** Invalid input and runtime failures return `False` with
  a descriptive message.
- **Zip-slip protection is built into every extraction method, not a
  separate opt-in call.** See
  [Names that leave the destination](Documentation/ExtractionSafety.md#names-that-leave-the-destination).
- **Limits: `0` is the default limit (1 GiB, 100:1, 10,000 entries); a
  negative value (`-1`) means no limit.** An unset Pega number is `0`, so it
  cannot turn a zip-bomb check off by mistake. See
  [Size and ratio limits](Documentation/ExtractionSafety.md#size-and-ratio-limits).
- **`ExtractArchiveWithPassword` rejects ZipCrypto archives by default**,
  because ZipCrypto cannot detect tampering. See
  [its limits](Documentation/CreateExtract.md#extractarchivewithpassword).
- **CRC-32 is computed independently, never trusted from the archive**, by
  `ValidateArchiveCrc`/`Json`. .NET performs no automatic CRC check on read,
  so the plain extraction methods do not notice a corrupted entry.
- **Only `CreateEncryptedArchive` and `ExtractArchiveWithPassword` can create
  and open a password-protected archive.** They use `ICSharpCode.SharpZipLib`.
  Updates also use that library to check encrypted files before writing.
  The other methods use `System.IO.Compression`, which can tell that an entry
  is encrypted, but cannot decrypt or extract one under any circumstance.
  Plain extraction, rename and merge refuse encrypted files they would read. See
  [Encrypted entries in the plain methods](Documentation/ExtractionSafety.md#encrypted-entries-in-the-plain-methods).
- **Names in messages are escaped and shortened.** Control
  characters, line and paragraph separators, text-direction characters and broken
  surrogates in an entry name (or a path made from one) show as `\uXXXX`, and a
  name over 120 characters keeps its start and end with `...` between. The
  exception text of an unexpected failure is escaped too. The JSON outputs and
  `matchedEntryName` keep the exact name, because automations use them as data.
  An automation must not compare whole messages.
- **No `Simple`-suffix signature collisions exist in this component.** Every
  method pair with a similar shape differs in its number of inputs
  (`ExtractArchive`/`ExtractArchiveSimple`, `CreateDiagnosticBundle`/`Simple`)
  or has distinct names (`ValidateArchiveCrc`/`ValidateArchiveCrcJson`,
  `TryGetArchiveMetadata`/`ListArchiveContentsJson`).
- **Behavior changes for existing automations.**
  1. A limit of `0` is now the default limit, not "no limit". Pass `-1` to turn a
     limit off. This also applies to `maxEntryCount`.
  2. On .NET 8, a Stored entry that is longer than it declares now fails the
     extraction (it passed before).
  3. Extraction fails when a folder below the destination is a link or junction.
  4. Extraction fails when two entries reach one file through an alias, and with
     `overwrite: true` when two existing targets are one file. A symbolic link
     to a file at a target is not an alias: with `overwrite: true` it is replaced
     by a normal file, and what it pointed to is not changed.
  5. `AddOrReplaceFilesInArchive` and `RenameArchiveEntry` reject names with
     `..`, a drive or a leading separator.
  6. `RenameArchiveEntry` fails for an entry above 1 GiB or 100:1.
  7. Messages show entry names escaped and shortened; they no longer contain a
     raw control character.
  8. Files are written in a different order (new files first, replaced files
     last); only a program that watches the folder can see this.
  9. `RemoveArchiveEntry`, `RenameArchiveEntry` and `AddOrReplaceFilesInArchive`
     now return `false` if an encrypted empty file or a ZipCrypto file with a data
     descriptor would stay. This includes every legacy file from `CreateEncryptedArchive`
     and some additions that worked on .NET 10. [Extract and recreate the archive](Documentation/UpdateMerge.md#updating-an-encrypted-archive).
  10. Plain extraction, rename and merge now return `false` and name the encrypted file
      when asked to read it. Previously they could return `true` with wrong content
      for files stored without compression. `ExtractSingleFile` can still extract a
      plain file from the same archive.
  11. `CreateDiagnosticBundle`, `MergeArchives`, `RenameArchiveEntry` and
      `AddOrReplaceFilesInArchive` now compare file names using extraction's
      same-file rule (ignoring case, path separators, trailing dots/spaces and
      Windows-illegal characters). A bundle with `manifestText` reserves
      `manifest.txt` and numbers a colliding source file; `MergeArchives`
      numbers case/spelling collisions (such as `a_2.txt`); `RenameArchiveEntry`
      returns `false` when the target collides with another entry; and
      `AddOrReplaceFilesInArchive` replaces any colliding entry under the new
      name instead of keeping both.
- **Guard tests.** `ArchiveUtils.Tests` (in this folder) runs on .NET 8 and
  .NET 10 (the two runtimes of the library), and on Linux too. It covers real
  behavior and not just guard clauses: actual archives, a reproduced zip-slip
  attempt, a corrupted-CRC entry, and zip-bomb-style size/ratio fixtures.
- **Methods with their own limits.** Read them before you use the method:
  - Create & Publish: [`CreateArchive`](Documentation/CreateExtract.md#createarchive)
  - Create Encrypted: [`CreateEncryptedArchive`](Documentation/CreateExtract.md#createencryptedarchive)
  - Extract: [`ExtractArchive`](Documentation/CreateExtract.md#extractarchive), [`ExtractArchiveSimple`](Documentation/CreateExtract.md#extractarchivesimple)
  - Extract — Single File: [`ExtractSingleFile`](Documentation/CreateExtract.md#extractsinglefile), [`ExtractFirstMatchingFile`](Documentation/CreateExtract.md#extractfirstmatchingfile)
  - Extract Encrypted: [`ExtractArchiveWithPassword`](Documentation/CreateExtract.md#extractarchivewithpassword)
  - Inspect: [`ListArchiveContentsJson`](Documentation/Inspect.md#listarchivecontentsjson)
  - Validate: [`ValidateArchiveCrc`](Documentation/Validate.md#validatearchivecrc), [`ValidateArchiveCrcJson`](Documentation/Validate.md#validatearchivecrcjson), [`HasEncryptedEntries`](Documentation/Validate.md#hasencryptedentries)
  - Diagnostic Bundles: [`CreateDiagnosticBundle`](Documentation/DiagnosticBundles.md#creatediagnosticbundle), [`CreateDiagnosticBundleSimple`](Documentation/DiagnosticBundles.md#creatediagnosticbundlesimple)
  - Update Existing Archive: [`AddOrReplaceFilesInArchive`](Documentation/UpdateMerge.md#addorreplacefilesinarchive), [`RemoveArchiveEntry`](Documentation/UpdateMerge.md#removearchiveentry), [`RenameArchiveEntry`](Documentation/UpdateMerge.md#renamearchiveentry)
  - Merge: [`MergeArchives`](Documentation/UpdateMerge.md#mergearchives)
