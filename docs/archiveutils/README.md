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

Like `FileWatchUtils`, every method except `CreateEncryptedArchive`/
`ExtractArchiveWithPassword` is plain cross-platform BCL
(`System.IO.Compression`, `System.IO`) — the `-windows`
target framework is kept only for suite consistency. The one exception is
internal: on Windows, the extraction methods read the identity of a file
(`GetFileInformationByHandle`) to find two entries that reach one file.
The two password methods
depend on `ICSharpCode.SharpZipLib` (also cross-platform), the only
dependency in this component, added because `System.IO.Compression` cannot
write or read encrypted ZIP entries under any circumstance. Its `.Tests`
project gets real, full functional coverage on Linux (real archives, real
corrupted bytes, real path-traversal attempts, real password-protected
archives), not just guard-clause coverage.

## Types

### `ArchiveEntryInfo`
The JSON shape produced by `ListArchiveContentsJson`/`ValidateArchiveCrcJson`:
`FullName`, `Length`, `CompressedLength`, `CompressionRatio`,
`LastWriteUtcIso8601`, `Crc32`, `IsEncrypted`, `IsDirectory`.

## Constructors

| Constructor | Description |
|---|---|
| `ArchiveUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `ArchiveUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Create & Publish

| Method | Signature | Description |
|---|---|---|
| `CreateArchive` | `bool CreateArchive(string sourceDirectoryPath, string archivePath, bool overwrite, bool includeBaseDirectory, bool normalizeTimestamps, string normalizedTimestampUtcIso8601, out string message)` | Creates a ZIP archive from a directory, built to a temp file and published atomically only once complete - never a partially-written archive at the final path. |

### Create Encrypted

| Method | Signature | Description |
|---|---|---|
| `CreateEncryptedArchive` | `bool CreateEncryptedArchive(string sourceDirectoryPath, string archivePath, string password, bool overwrite, bool includeBaseDirectory, bool useLegacyZipCrypto, out string message)` | Creates a password-protected ZIP archive from a directory, via `ICSharpCode.SharpZipLib`. AES-256 by default; `useLegacyZipCrypto: true` opts into the older, weaker ZipCrypto scheme for compatibility with tools that can't read AES-encrypted zips. |

### Extract

| Method | Signature | Description |
|---|---|---|
| `ExtractArchive` | `bool ExtractArchive(string archivePath, string destinationDirectoryPath, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, bool preserveTimestamps, out string message)` | Extracts a ZIP archive to a directory. Scans declared entry sizes/ratios first and fails closed - extracting nothing - if either limit would be exceeded, and counts the bytes really written. `0` means the default limit (1 GiB, 100:1); a negative value (such as `-1`) means no limit. Also rejects an archive of more than 10,000 entries, or one that would create more than 10,000 files and folders. If it fails later, it removes every file and folder it created. |
| `ExtractArchive` | `bool ExtractArchive(string archivePath, string destinationDirectoryPath, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, int maxEntryCount, bool preserveTimestamps, out string message)` | Same, with the entry-count limit as an input. `0` means the default of 10,000; a negative value means no limit. |
| `ExtractArchiveSimple` | `bool ExtractArchiveSimple(string archivePath, string destinationDirectoryPath, bool overwrite, out string message)` | Same, defaulting to a 1 GiB total-size limit, a 100:1 compression-ratio limit and a 10,000-entry limit. |

### Extract — Single File

| Method | Signature | Description |
|---|---|---|
| `ExtractSingleFile` | `bool ExtractSingleFile(string archivePath, string entryFullName, string destinationDirectoryPath, bool overwrite, long maxExpandedSizeBytes, double maxCompressionRatio, out string message)` | Extracts one entry by its exact name. Guarded against path traversal (the destination check is case-sensitive) - .NET's per-entry extraction API has no built-in protection. If it fails, an existing file keeps its old content. |
| `ExtractFirstMatchingFile` | `bool ExtractFirstMatchingFile(string archivePath, string entryNamePattern, string destinationDirectoryPath, bool overwrite, long maxExpandedSizeBytes, double maxCompressionRatio, out string matchedEntryName, out string message)` | Extracts the first entry matching a glob pattern (e.g. `"*.csv"`) instead of an exact name. Same guards as `ExtractSingleFile`. |

### Extract Encrypted

| Method | Signature | Description |
|---|---|---|
| `ExtractArchiveWithPassword` | `bool ExtractArchiveWithPassword(string archivePath, string destinationDirectoryPath, string password, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, out string message)` | Extracts a password-protected ZIP archive, via `ICSharpCode.SharpZipLib`. The only extraction method able to open an encrypted entry; same zip-slip guard and declared-size/ratio pre-check as `ExtractArchive`; also fails if an entry's real size or CRC-32 does not match its header, and removes what it wrote when it fails. Also rejects an archive of more than 10,000 entries, or one that would create more than 10,000 files and folders. | **Rejects an archive with a ZipCrypto entry** (see the notes).
| `ExtractArchiveWithPassword` | `bool ExtractArchiveWithPassword(string archivePath, string destinationDirectoryPath, string password, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, int maxEntryCount, out string message)` | Same, with the entry-count limit as an input. `0`/negative means no limit. Still rejects ZipCrypto. |
| `ExtractArchiveWithPassword` | `bool ExtractArchiveWithPassword(string archivePath, string destinationDirectoryPath, string password, bool overwrite, long maxTotalExpandedSizeBytes, double maxCompressionRatio, bool allowLegacyZipCrypto, out string message)` | Same, but `allowLegacyZipCrypto: true` also extracts ZipCrypto entries, which are not protected against tampering. `false` is the same as the first method above. Uses the default limit of 10,000 entries. There is no overload with both `maxEntryCount` and `allowLegacyZipCrypto`: a ZipCrypto archive of more than 10,000 entries (or one that would create more than 10,000 files and folders) cannot be extracted with any of the three. |

### Inspect

| Method | Signature | Description |
|---|---|---|
| `ListArchiveContentsJson` | `bool ListArchiveContentsJson(string archivePath, out string json, out string message)` | Lists every entry as a JSON array, without extracting anything - the pre-flight method for inspecting `IsEncrypted`/`Crc32`/sizes before committing to extraction. |
| `TryGetArchiveMetadata` | `bool TryGetArchiveMetadata(string archivePath, out int entryCount, out long totalUncompressedBytes, out long totalCompressedBytes, out bool hasEncryptedEntries, out string message)` | Gets summary metadata: entry count, total declared sizes, and whether any entry is encrypted. |

### Validate

| Method | Signature | Description |
|---|---|---|
| `ValidateArchiveCrc` | `bool ValidateArchiveCrc(string archivePath, out bool allEntriesValid, out string message)` | Verifies every non-encrypted entry's actual content against its declared CRC-32. |
| `ValidateArchiveCrcJson` | `bool ValidateArchiveCrcJson(string archivePath, out string json, out string message)` | Same, reporting a JSON array with each entry's declared/computed CRC-32 and status (`"Valid"`, `"Mismatch"`, or `"SkippedEncrypted"`). |
| `HasEncryptedEntries` | `bool HasEncryptedEntries(string archivePath, out bool hasEncryptedEntries, out string message)` | Fast scan for any encrypted entry, stopping at the first one found. Detection only. |

### Diagnostic Bundles

| Method | Signature | Description |
|---|---|---|
| `CreateDiagnosticBundle` | `bool CreateDiagnosticBundle(string sourceFilePathsCsv, string outputArchivePath, bool overwrite, string manifestText, out string message)` | Zips a list of files into a diagnostic/failure bundle, with an optional `manifest.txt` entry, published atomically like `CreateArchive`. |
| `CreateDiagnosticBundleSimple` | `bool CreateDiagnosticBundleSimple(string sourceFilePathsCsv, string outputDirectoryPath, out string createdArchivePath, out string message)` | Same, auto-naming the archive with a timestamp (`diagnostic-bundle-yyyyMMdd-HHmmss.zip`) and returning its resolved path. |

### Update Existing Archive

| Method | Signature | Description |
|---|---|---|
| `AddOrReplaceFilesInArchive` | `bool AddOrReplaceFilesInArchive(string archivePath, string sourceFilePathsCsv, string entryNamesCsv, out string message)` | Adds files to an existing archive, replacing any existing entry of the same name. `entryNamesCsv` is an optional parallel CSV giving each file's exact archive path/name; blank falls back to the file's own name at the archive root. Built on the same copy-then-atomically-publish discipline as `CreateArchive`. |
| `RemoveArchiveEntry` | `bool RemoveArchiveEntry(string archivePath, string entryFullName, out string message)` | Removes one named entry from an existing archive. |
| `RenameArchiveEntry` | `bool RenameArchiveEntry(string archivePath, string entryFullName, string newEntryName, out string message)` | Renames one entry in an existing archive, preserving its content and timestamp. Fails, without modifying the archive, if the target name is already taken. |

### Merge

| Method | Signature | Description |
|---|---|---|
| `MergeArchives` | `bool MergeArchives(string firstArchivePath, string secondArchivePath, string outputArchivePath, bool overwrite, out string message)` | Builds a new archive from every entry in two existing archives, without modifying either input. A name collision is disambiguated with a numeric suffix, the same convention `CreateDiagnosticBundle` uses. |

## Notes & Caveats

- **Never throws.** Invalid input and runtime failures return `False` with
  a descriptive message.
- **Zip-slip protection is built into every extraction method, not a
  separate opt-in call.** .NET's per-entry extraction API does not reject
  a traversal attempt on its own (verified empirically during design, not
  assumed), so every method routes through a shared internal guard before
  writing a single byte. On Windows, `ExtractArchive` no longer changes
  characters that a file name cannot hold (such as `:` or `?`) to `_`: an
  archive with such a name fails.
- **A failed plain extraction cleans up.** `ExtractArchive`/
  `ExtractArchiveSimple`, `ExtractSingleFile` and `ExtractFirstMatchingFile`
  write each entry to a temp file and move it into place only once it is
  complete. If the extraction fails (an encrypted or unreadable entry, an
  existing file with `overwrite: false`, a path-traversal entry), every file
  and folder the call created is removed, and the file that the failed entry
  would replace keeps its old content. Two limits: a file that an earlier
  entry of the same `ExtractArchive` call already replaced under
  `overwrite: true` cannot be restored, and clean-up never deletes through a
  link in the destination, so a file written through a link that another
  program made during the call stays.
- **Extraction refuses to write through a link or junction below the
  destination.** If a folder between the destination and a file or
  folder entry is a symbolic link or a junction, the call fails with a message,
  before the first write, and nothing is written outside the destination. The
  destination itself may be a link, and a cloud-synced folder (a reparse point
  that is not a link) is not refused. **Behavior change:** an automation that
  extracted into a tree with links or junctions below the destination now
  fails. **Race that remains:** a link that another program makes between the
  last check and the write is not detected (the check runs before the first
  write and again before each one). Neither the check nor the clean-up writes
  or deletes outside the destination.
- **Two entries that reach one file fail the call.** Besides the
  duplicate-name check, which predicts collisions from the names, the shared
  writer finds two entries that reach one file through an alias that no name
  rule predicts (an 8.3 name, a link). With `overwrite: true`, two existing
  targets with one file identity fail the call before any old file is replaced.
  New files are written with `File.Move(overwrite: false)`, so a file that
  appeared in the meantime fails the call and is rolled back, and old files are
  replaced last. Two hard links to one file are rejected with `overwrite: true`
  (fails closed). Messages that name the files show them escaped (below).
- **Archives with duplicate entry names are rejected by every extraction
  method.** `ExtractArchive`, `ExtractArchiveSimple`, `ExtractSingleFile`,
  `ExtractFirstMatchingFile` and `ExtractArchiveWithPassword` return `False`,
  and write nothing, when two file entries would extract to the same file,
  even when the requested entry itself is unique. Otherwise one method could
  give the first duplicate and another the last, so content checked through
  one path could differ from what another writes. Names count as the same
  when they differ only in case, in `\` vs `/`, in `./`, `//` or `..`
  segments, in trailing dots or spaces, or in characters that Windows
  does not allow in a file name (`:*?"<>|`, compared as `_`). On Linux `\` is checked both as a separator
  and as a plain character; on Windows only as a separator (so
  `invoice.txt` and `a\b/../invoice.txt` are two files there). A name that
  cannot be resolved (too long, or outside the destination) has no key and
  is skipped; every extraction method rejects it. A segment that looks like a
  Windows short name (`PROGRA~1`, `LONGNA~1.TXT`) is rejected when its folder
  holds another entry, and on Windows every extraction method rejects any name
  with `:` (an NTFS stream). Repeated directory entries are allowed.
  `ListArchiveContentsJson` still lists every entry.
- **Zip-bomb checks use declared sizes, and every extraction path counts the
  real bytes.** Size/ratio limits are checked against the archive's declared
  `Length`/`CompressedLength` before extraction. Then every extraction method
  (plain and password) counts the bytes it really writes, fails as soon as an
  entry passes its declared size or the total passes the total limit, and
  fails when an entry is shorter than declared. The plain paths used to rely
  on .NET to stop at the declared size. That holds on **.NET 10 only**: on
  **.NET 8** the stream of a Stored entry gives its compressed size, so a
  Stored entry that declares 1,000 bytes and holds 10 MB passed a 1 MB limit
  and wrote 10 MB (measured on both runtimes). On .NET 8 such an
  archive now fails; on .NET 10 the stream still stops at 1,000 bytes and the
  call succeeds with a file of the declared size (use `ValidateArchiveCrc` to
  detect such an archive). **Limits: `0` is the default limit (1 GiB, 100:1,
  10,000 entries); a negative value (`-1`) means no limit.** An unset Pega
  number is `0`, so it can no longer turn the check off by mistake.
- **Bulk extraction has an entry-count limit: 10,000 by default.**
  `ExtractArchive`, `ExtractArchiveSimple` and `ExtractArchiveWithPassword`
  reject an archive with more entries than the limit before they create any
  file or folder. Files and folder entries both count. The distinct files and
  folders that the archive would create are held to the same limit, so parent
  folders with no entry of their own count too (once each, by exact case): a
  few entries with very deep names can otherwise create many folders. Without this limit, an
  archive of many empty files passes every size limit. **Behavior change:**
  earlier versions extracted such an archive. To extract a real archive of more
  than 10,000 entries, use the overload with `maxEntryCount`. The limit does
  not cover:
  - the memory to read the archive's entry list on the plain paths, which .NET
    reads in full before the entries can be counted (about 600 bytes for each
    entry, so it is bounded by the size of the archive file);
  - the methods that do not extract the whole archive (single-file extraction,
    inspect, validate, update and merge).
- **`ExtractArchiveWithPassword` checks integrity and cleans up on
  failure.** It checks the CRC-32 of each entry that carries one
  (SharpZipLib does not), checks the AES authentication code over all of an
  AES entry's encrypted data before decrypting it, and holds the real bytes
  to each entry's declared size and to the total limit. It rejects an
  archive with data before or after it (such as a self-extracting archive)
  and an archive with an unencrypted file entry. Each entry is written to a temp file and moved into
  place only once it passed its checks; if the extraction fails (wrong
  password, tampered or oversized entry, a path-traversal entry), every
  file and folder it created is removed. A file it already replaced under
  `overwrite: true` cannot be restored, and nothing is deleted through a
  link in the destination.
- **`ExtractArchiveWithPassword` rejects ZipCrypto archives by default.**
  ZipCrypto cannot detect tampering: someone without the password can change
  an entry and fix its CRC-32. An archive with a ZipCrypto file entry, also
  one mixed with AES entries, is rejected before anything is written.
  **Behavior change:** earlier versions extracted these archives. An existing
  automation that extracts ZipCrypto archives still loads, but the call now
  returns `false` until you change it to the overload with
  `allowLegacyZipCrypto: true`. Many tools make ZipCrypto archives by default
  when they set a password on a `.zip`, so check archives that come from other
  parties. Use the overload only when you trust the source and the transfer of
  the archive; if you can, ask the sender for an AES-256 archive. AES archives
  are not affected.
  The overload with `maxEntryCount` also rejects ZipCrypto, and the overload
  with `allowLegacyZipCrypto` uses the default limit of 10,000 entries, so a
  ZipCrypto archive of more than 10,000 entries cannot be extracted with any of
  the three overloads.
- **CRC-32 is computed independently, never trusted from the archive.**
  .NET performs no automatic CRC check on read - a corrupted entry
  otherwise reads back silently with no error. `ValidateArchiveCrc`/`Json`
  decompress and hash each entry themselves (streamed, never a full entry
  buffered into memory) and compare against the declared checksum.
- **Encrypted entries are detection-only via `System.IO.Compression`,
  but not via this component as a whole.** `IsEncrypted`/
  `HasEncryptedEntries` report whether an entry is password-protected using
  `System.IO.Compression`, which cannot decrypt or extract one under any
  circumstance. `CreateEncryptedArchive`/`ExtractArchiveWithPassword` are
  the exception - backed by `ICSharpCode.SharpZipLib` instead, they can
  create and open a password-protected archive. `ValidateArchiveCrcJson`
  still never opens an encrypted entry; it's reported as
  `"SkippedEncrypted"`, never attempted or treated as a mismatch.
- **`CreateEncryptedArchive` defaults to AES-256**, the modern, strong
  choice; `useLegacyZipCrypto: true` opts into the older ZipCrypto scheme
  only for compatibility with tools that can't read AES-encrypted zips (ZipCrypto
  is weak and cannot detect tampering; the designer text says so). To
  extract such an archive with this component, use the
  `ExtractArchiveWithPassword` overload with `allowLegacyZipCrypto: true`.
- **Names in messages are escaped and shortened.** Control
  characters, line and paragraph separators, text-direction characters and broken
  surrogates in an entry name (or a path made from one) show as `\uXXXX`, and a
  name over 120 characters keeps its start and end with `...` between. The
  exception text of an unexpected failure is escaped too. The JSON outputs and
  `matchedEntryName` keep the exact name, because automations use them as data.
  An automation must not compare whole messages.
- **`AddOrReplaceFilesInArchive` and `RenameArchiveEntry` reject unsafe entry
  names.** A new name that starts with `/` or `\` (UNC too), has a
  drive prefix such as `C:` (on every OS) or has a `..` segment fails, and the
  archive is not changed. The old name in `RenameArchiveEntry` is not checked, so
  a bad archive can be repaired. `MergeArchives` still copies the names of its
  inputs.
- **`RenameArchiveEntry` applies the default limits.** It checks the
  declared size (1 GiB) and ratio (100:1) before it reads the entry and counts the
  real bytes, so an entry above a limit fails and the archive is not changed.
  **Behavior change:** renaming an entry above 1 GiB or 100:1 (such as a very
  repetitive log) now fails; there is no overload to raise the limit. The entry
  is copied through a temp file (no extra copies in memory), but an accepted
  entry still uses memory up to its own size, because the update mode of
  `System.IO.Compression` keeps a changed entry in memory.
- **`RenameArchiveEntry` recompresses the entry** (always
  `CompressionLevel.Optimal`) since `ZipArchiveEntry` exposes no way to
  read back its original compression level for a byte-for-byte raw copy -
  content is identical, only physical size may shift slightly.
- **`AddOrReplaceFilesInArchive` always replaces a same-named entry** -
  there's no separate "add" vs. "replace" mode. A fallback entry name
  (when `entryNamesCsv` is blank) is disambiguated with a numeric suffix
  only against other newly-added files in the same call, never against a
  pre-existing entry, since replacing a same-named existing entry is the
  intended behavior.
- **`MergeArchives` never modifies either input** - it always builds a
  third, new archive (which may reuse one input's own path), built
  atomically like `CreateArchive`.
- **The ZIP/DOS timestamp format has no time-zone field.** Only the
  wall-clock date/time round-trips through an entry's `LastWriteTime` -
  reading it back reattaches whatever machine's *local* offset, not the
  offset originally supplied. `CreateArchive`'s "preserve" mode therefore
  timestamps entries using each source file's own local last-write time
  (not UTC) to match this format's actual semantics; supported range is
  1980-01-01 through 2107-12-31, with 2-second resolution - an out-of-range
  timestamp is a guarded, specific failure rather than a leaked exception.
- **`ExtractArchive`'s `preserveTimestamps`** controls only the
  *extracted-file* last-write time (`false` sets it to "now", and leaves
  every other file in the destination alone); it's
  independent from `CreateArchive`'s timestamp handling.
- **Directory entries may be implicit.** Some ZIP writers omit explicit
  directory entries entirely - `IsDirectory` in `ArchiveEntryInfo` reflects
  only entries actually present in the archive, not directories implied by
  nested file paths.
- **`CreateDiagnosticBundle` disambiguates duplicate file names** with a
  numeric suffix (`log.txt`, `log_2.txt`, ...) rather than overwriting one
  source file's entry with another's.
- **No `Simple`-suffix signature collisions exist in this component** -
  every method pair that shares a similar shape differs in arity
  (`ExtractArchive`/`ExtractArchiveSimple`,
  `CreateDiagnosticBundle`/`Simple`), and every same-shaped-input pair uses
  distinct names instead of an ambiguous overload
  (`ValidateArchiveCrc`/`ValidateArchiveCrcJson`,
  `TryGetArchiveMetadata`/`ListArchiveContentsJson`) - a genuine, notable
  difference from every other component in this suite.
- **Behavior changes for existing automations.**
  1. A limit of `0` is now the default limit, not "no limit". Pass `-1` to turn a
     limit off. This also applies to `maxEntryCount`.
  2. On .NET 8, a Stored entry that is longer than it declares now fails the
     extraction (it passed before).
  3. Extraction fails when a folder below the destination is a link or junction.
  4. Extraction fails when two entries reach one file through an alias, and with
     `overwrite: true` when two existing targets are one file.
  5. `AddOrReplaceFilesInArchive` and `RenameArchiveEntry` reject names with
     `..`, a drive or a leading separator.
  6. `RenameArchiveEntry` fails for an entry above 1 GiB or 100:1.
  7. Messages show entry names escaped and shortened; they no longer contain a
     raw control character.
  8. Files are written in a different order (new files first, replaced files
     last); only a program that watches the folder can see this.
- **Guard tests.** `ArchiveUtils.Tests` (in this folder) runs on .NET 8 and
  .NET 10 (the two runtimes of the library) and covers not just
  guard clauses but real functional behavior - actual archives, an actual
  reproduced zip-slip attempt, an actual corrupted-CRC entry, and actual
  zip-bomb-style size/ratio fixtures. It runs on Linux too - see
  `TESTING.md` at the repo root.
