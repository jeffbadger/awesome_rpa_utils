# Create and extract

[Find a method](../../../CrossReference.md#archiveutils) · [Exact signatures](../README.md#create--publish) · [All pages](README.md)

Make a ZIP archive from a folder, and extract one, with or without a password.

> [!WARNING]
> **Check an archive from another party before you trust its content.** The plain extract methods do not check the CRC-32.
>
> 1. Extract the whole archive to a work folder, with limits. If you extract only one file, look at the totals with
>    [`TryGetArchiveMetadata`](Inspect.md#trygetarchivemetadata) before step 2: the limits were checked for that one entry only.
>    That is a weaker check, because an archive can lie about its sizes.
> 2. Before you use the files, call [`ValidateArchiveCrc`](Validate.md#validatearchivecrc). Do not call it before the
>    extraction: it has no limits, so a small archive that expands to a huge size can keep it busy for a very long time.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- [A path that names a pipe](#a-path-that-names-a-pipe) is refused.
- **For the extract methods:** `0` is the default limit (1 GiB, 100:1, 10,000 entries), and `-1` is no limit. What they
  refuse, and why, is on the page [Extraction safety](ExtractionSafety.md).

**On this page:** [CreateArchive](#createarchive) · [CreateEncryptedArchive](#createencryptedarchive) · [ExtractArchive](#extractarchive) · [ExtractArchiveSimple](#extractarchivesimple) · [ExtractSingleFile](#extractsinglefile) · [ExtractFirstMatchingFile](#extractfirstmatchingfile) · [ExtractArchiveWithPassword](#extractarchivewithpassword) · [A path that names a pipe](#a-path-that-names-a-pipe)

## CreateArchive

Creates a ZIP archive from the content of a folder and its subfolders.

**In:** sourceDirectoryPath, archivePath, overwrite, includeBaseDirectory, normalizeTimestamps, normalizedTimestampUtcIso8601

- `includeBaseDirectory`: `true` puts the name of the source folder before each entry.
- `normalizeTimestamps`: `false` keeps the time of each file. `true` gives every entry the time in
  `normalizedTimestampUtcIso8601`, or 1980-01-01 when that is empty.

**Example.** The automation zips a completed output folder.

```csharp
bool ok = az.CreateArchive(outputDirectory, archivePath, overwrite: false, includeBaseDirectory: false,
    normalizeTimestamps: false, normalizedTimestampUtcIso8601: null, out string message);
```

The archive is built in a temp file, and only renamed into place once it is complete. So a reader can never see a
partially written archive at `archivePath`.

**Example.** The automation builds a reproducible archive: the same bytes on every run. Every entry gets the same fixed time
and not the last-write time of its file.

```csharp
bool ok = az.CreateArchive(sourceDirectory, archivePath, overwrite: true, includeBaseDirectory: false,
    normalizeTimestamps: true, normalizedTimestampUtcIso8601: "1980-01-01T00:00:00Z", out string message);
```

**Limits**

- **A ZIP archive has no time zone.** Only the date and time on the clock are kept. A machine that reads the entry adds its
  own local offset, not the one that you supplied. So with `normalizeTimestamps: false`, an entry gets the local last-write
  time of its file, not UTC.
- A time must be from 1980-01-01 through 2107-12-31, with a resolution of 2 seconds. A file with a time outside that range
  fails the call, with a message that says so.

## CreateEncryptedArchive

Creates a ZIP archive with a password from the content of a folder and its subfolders. It uses AES-256, unless you ask for
the old ZipCrypto.

**In:** sourceDirectoryPath, archivePath, password, overwrite, includeBaseDirectory, useLegacyZipCrypto

**Example.** The automation protects a folder of reports before it sends them. The password comes from a credential store
and is never written in the automation.

```csharp
bool ok = az.CreateEncryptedArchive(reportDirectory, archivePath, password, overwrite: false,
    includeBaseDirectory: false, useLegacyZipCrypto: false, out string message);
```

It is built in a temp file and renamed into place once it is complete, as with [`CreateArchive`](#createarchive).

**Limits**

- **`useLegacyZipCrypto: true` is weak, and it cannot detect changes.** Use it only for a tool that cannot read a ZIP archive
  with AES. AES-256 is the modern, strong choice.
  Each legacy file uses a data descriptor, so [updates](UpdateMerge.md#updating-an-encrypted-archive) fail
  while another such file stays. An empty encrypted file that stays also blocks updates, even with AES.
- To extract a ZipCrypto archive with this component, use [`ExtractArchiveWithPassword`](#extractarchivewithpassword) with
  `allowLegacyZipCrypto: true`.
- The names of the entries are not encrypted: [`ListArchiveContentsJson`](Inspect.md#listarchivecontentsjson) shows them
  without a password.
- A time must be from 1980-01-01 through 2107-12-31, as with [`CreateArchive`](#createarchive).

## ExtractArchive

Extracts a ZIP archive to a folder, with your own limits. If the archive declares more than a limit, nothing is extracted.

**In:** archivePath, destinationDirectoryPath, overwrite, maxTotalExpandedSizeBytes, maxCompressionRatio [maxEntryCount], preserveTimestamps

- `maxTotalExpandedSizeBytes`: the largest total size after extraction.
- `maxCompressionRatio`: the highest ratio of one entry.
- `maxEntryCount`: the most entries, files and folders together. It is 10,000 when you leave it out.
- `preserveTimestamps`: `true` keeps the time of each entry. `false` gives each extracted file the current time.

**Example.** The automation extracts an intake archive, protected against one that is too large or malicious.

```csharp
bool ok = az.ExtractArchive(intakeZipPath, workingDirectory, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0,
    preserveTimestamps: true, out string message);

if (!ok)
{
    // message gives the reason, such as the entry and the limit it broke.
    // Every file and folder that the call created is removed.
}
```

**Example.** The automation expects an archive with more than 10,000 entries.

```csharp
bool ok = az.ExtractArchive(intakeZipPath, workingDirectory, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0,
    maxEntryCount: 50_000, preserveTimestamps: true, out string message);
```

**Limits**

- **`0` is the default limit (1 GiB, 100:1, 10,000 entries), and a negative value, such as `-1`, is no limit.** The bytes that
  are really written are counted too. See [Size and ratio limits](ExtractionSafety.md#size-and-ratio-limits).
- The archive may not have more than 10,000 entries, and may not create more than 10,000 files and folders, unless you set
  `maxEntryCount`. See [The limit of 10,000 entries](ExtractionSafety.md#the-limit-of-10000-entries).
- **The CRC-32 is not checked:** a corrupted entry can be extracted without an error. Before you use
  the content, call [`ValidateArchiveCrc`](Validate.md#validatearchivecrc), and read its limits: it reads the whole archive,
  with no limit on the size.
- **It refuses an archive containing an encrypted file before writing anything.** See
  [Encrypted entries in the plain methods](ExtractionSafety.md#encrypted-entries-in-the-plain-methods).
- A failed call removes every file and folder that it created. But with `overwrite: true`, a file that an earlier entry of
  the same call already replaced cannot be restored, and a file that was written through a link that another program made
  during the call stays. See [When an extraction fails](ExtractionSafety.md#when-an-extraction-fails).
- It fails, before the first write, when a folder below the destination on the way to an entry is a link or a junction. A
  link that another program makes between the last check and the write is not detected. See
  [Links below the destination](ExtractionSafety.md#links-below-the-destination).
- It fails when two entries would extract to one file, by their
  [names](ExtractionSafety.md#duplicate-entry-names) or by an
  [alias](ExtractionSafety.md#two-entries-that-reach-one-file) such as a hard link.
- A name that leaves the destination fails the call. On Windows, a name with a character that a file name cannot hold, such
  as `:` or `?`, fails too: it is no longer changed to `_`. See
  [Names that leave the destination](ExtractionSafety.md#names-that-leave-the-destination).
- `preserveTimestamps` is only about the last-write time of the extracted files. The other files in the destination are left
  alone, and the setting does not depend on how [`CreateArchive`](#createarchive) handles times.

## ExtractArchiveSimple

The same as `ExtractArchive`, with the default limits: 1 GiB, 100:1 and 10,000 entries. The time of each entry is kept.

**In:** archivePath, destinationDirectoryPath, overwrite

**Example.** The common case, without spelling out the limits.

```csharp
bool ok = az.ExtractArchiveSimple(intakeZipPath, workingDirectory, overwrite: false, out string message);
```

**Limits**

- An archive above 1 GiB in total, above 100:1 for one entry, or with more than 10,000 entries (or files and folders to
  create) is refused. To change a limit, use [`ExtractArchive`](#extractarchive).
- **The CRC-32 is not checked:** a corrupted entry can be extracted without an error. Before you use
  the content, call [`ValidateArchiveCrc`](Validate.md#validatearchivecrc), and read its limits: it reads the whole archive,
  with no limit on the size.
- **It refuses an archive containing an encrypted file before writing anything.** See
  [Encrypted entries in the plain methods](ExtractionSafety.md#encrypted-entries-in-the-plain-methods).
- A failed call removes what it created, with
  [two exceptions](ExtractionSafety.md#when-an-extraction-fails): a file that it already replaced with `overwrite: true`,
  and a file that was written through a link that another program made during the call.
- It fails for a [link or junction below the destination](ExtractionSafety.md#links-below-the-destination), but a link that
  another program makes between the last check and the write is not detected.
- It fails when two entries would extract to one file, by their
  [names](ExtractionSafety.md#duplicate-entry-names) or by an
  [alias](ExtractionSafety.md#two-entries-that-reach-one-file), and for a
  [name that leaves the destination](ExtractionSafety.md#names-that-leave-the-destination) or that Windows does not allow.

## ExtractSingleFile

Extracts one entry by its exact name.

**In:** archivePath, entryFullName, destinationDirectoryPath, overwrite, maxExpandedSizeBytes, maxCompressionRatio

- `entryFullName`: the exact path of the entry in the archive, as
  [`ListArchiveContentsJson`](Inspect.md#listarchivecontentsjson) gives it.

**Example.** The automation takes one known file out of an archive, without extracting the rest.

```csharp
bool ok = az.ExtractSingleFile(intakeZipPath, "invoices/2024-Q4.csv", workingDirectory,
    overwrite: false, maxExpandedSizeBytes: 50_000_000, maxCompressionRatio: 100.0, out string message);
```

The file goes to the same subfolder as in the archive: here `invoices\2024-Q4.csv` in `workingDirectory`.

**Limits**

- **`0` is the default limit (1 GiB, 100:1), and a negative value, such as `-1`, is no limit.** The bytes that are really
  written are counted too. See [Size and ratio limits](ExtractionSafety.md#size-and-ratio-limits).
- **The CRC-32 is not checked:** a corrupted entry can be extracted without an error. Before you use
  the content, call [`ValidateArchiveCrc`](Validate.md#validatearchivecrc), and read its limits: it reads the whole archive,
  with no limit on the size. This method checked only one entry, so first look at the totals with
  [`TryGetArchiveMetadata`](Inspect.md#trygetarchivemetadata). See
  [No limits against a zip bomb](Validate.md#no-limits-against-a-zip-bomb).
- **It refuses the selected file if encrypted. You can still extract a plain file from the same archive.** See
  [Encrypted entries in the plain methods](ExtractionSafety.md#encrypted-entries-in-the-plain-methods).
- **It refuses the whole archive when any two file entries would extract to one file**, also when the entry that you ask for
  is unique. See [Duplicate entry names](ExtractionSafety.md#duplicate-entry-names).
- If the call fails, an existing file keeps its old content, also with `overwrite: true`, and
  [what the call created is removed](ExtractionSafety.md#when-an-extraction-fails). Only a file that was written through a
  link that another program made during the call stays.
- It fails for a [link or junction below the destination](ExtractionSafety.md#links-below-the-destination), but a link that
  another program makes between the last check and the write is not detected.
- A [name that leaves the destination](ExtractionSafety.md#names-that-leave-the-destination) fails the call. With
  `overwrite: true`, a [symbolic link to a file](ExtractionSafety.md#two-entries-that-reach-one-file) at the target is
  replaced by a normal file.

## ExtractFirstMatchingFile

Extracts the first entry whose name matches a pattern, such as `*.csv`.

**In:** archivePath, entryNamePattern, destinationDirectoryPath, overwrite, maxExpandedSizeBytes, maxCompressionRatio

**Out:** matchedEntryName, the exact name of the entry that was extracted

**Example.** The automation needs the CSV file of an archive, and does not know its name in advance.

```csharp
bool ok = az.ExtractFirstMatchingFile(intakeZipPath, "*.csv", workingDirectory, overwrite: false,
    maxExpandedSizeBytes: 50_000_000, maxCompressionRatio: 100.0,
    out string matchedEntryName, out string message);

// matchedEntryName tells you which entry was actually extracted.
```

**Limits**

- **Only the first match is extracted**, in the order of the archive. The pattern is compared with the whole path of an
  entry, without case. So `*.csv` also finds `in/X.CSV`, and a pattern such as `in*` can match the folder entry `in/`.
- **`0` is the default limit (1 GiB, 100:1), and a negative value, such as `-1`, is no limit.** The bytes that are really
  written are counted too. See [Size and ratio limits](ExtractionSafety.md#size-and-ratio-limits).
- **The CRC-32 is not checked:** a corrupted entry can be extracted without an error. Before you use
  the content, call [`ValidateArchiveCrc`](Validate.md#validatearchivecrc), and read its limits: it reads the whole archive,
  with no limit on the size. This method checked only one entry, so first look at the totals with
  [`TryGetArchiveMetadata`](Inspect.md#trygetarchivemetadata). See
  [No limits against a zip bomb](Validate.md#no-limits-against-a-zip-bomb).
- **It refuses the selected file if encrypted. You can still extract a plain file from the same archive.** See
  [Encrypted entries in the plain methods](ExtractionSafety.md#encrypted-entries-in-the-plain-methods).
- **It refuses the whole archive when any two file entries would extract to one file**, also when the entry that matches is
  unique. See [Duplicate entry names](ExtractionSafety.md#duplicate-entry-names).
- If the call fails, an existing file keeps its old content, also with `overwrite: true`, and
  [what the call created is removed](ExtractionSafety.md#when-an-extraction-fails). Only a file that was written through a
  link that another program made during the call stays.
- It fails for a [link or junction below the destination](ExtractionSafety.md#links-below-the-destination), but a link that
  another program makes between the last check and the write is not detected.
- A [name that leaves the destination](ExtractionSafety.md#names-that-leave-the-destination) fails the call. With
  `overwrite: true`, a [symbolic link to a file](ExtractionSafety.md#two-entries-that-reach-one-file) at the target is
  replaced by a normal file.
- `matchedEntryName` is the exact name, as in the archive. It is not escaped as the names in `message` are, so it can hold
  control characters.

## ExtractArchiveWithPassword

Extracts a ZIP archive with a password. It is the only extract method that can open an encrypted entry. The time of each
entry is kept.

**In:** archivePath, destinationDirectoryPath, password, overwrite, maxTotalExpandedSizeBytes, maxCompressionRatio [maxEntryCount]<br>**or** archivePath, destinationDirectoryPath, password, overwrite, maxTotalExpandedSizeBytes, maxCompressionRatio, allowLegacyZipCrypto

**Example.** The automation opens a protected archive with AES. The password comes from a credential store.

```csharp
bool ok = az.ExtractArchiveWithPassword(protectedZipPath, workingDirectory, password, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0, out string message);
```

**Example.** The automation expects a protected archive with more than 10,000 entries.

```csharp
bool ok = az.ExtractArchiveWithPassword(protectedZipPath, workingDirectory, password, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0,
    maxEntryCount: 50_000, out string message);
```

**Example.** The automation extracts an old ZipCrypto archive. You trust its source and its transfer.

```csharp
bool ok = az.ExtractArchiveWithPassword(protectedZipPath, workingDirectory, password, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0,
    allowLegacyZipCrypto: true, out string message);
```

**Limits**

- **An archive with a ZipCrypto file entry is refused by default**, also one that is mixed with AES entries. Nothing is
  written. Many tools make ZipCrypto archives by default when they set a password on a `.zip`, so check the archives that
  come from other parties. AES archives are not affected.
- **With `allowLegacyZipCrypto: true`, nothing protects a ZipCrypto entry against changes.** Someone without the password can
  change an entry and fix its CRC-32, and the call extracts it without an error. Use `true` only when you trust the source
  and the transfer of the archive. If you can, ask the sender for an AES-256 archive.
- **No overload has both `maxEntryCount` and `allowLegacyZipCrypto`.** The one with `maxEntryCount` always refuses ZipCrypto,
  and the one with `allowLegacyZipCrypto` always has the limit of 10,000 entries. So a ZipCrypto archive of more than 10,000
  entries, or one that would create more than 10,000 files and folders, cannot be extracted with any of the three.
- **Behavior change:** earlier versions extracted ZipCrypto archives. An existing automation that does so still loads, but
  the call returns `false` until you change it to the overload with `allowLegacyZipCrypto: true`.
- **`0` is the default limit (1 GiB, 100:1, 10,000 entries), and a negative value, such as `-1`, is no limit.** The real bytes
  are held to the declared size of each entry and to the total limit. See
  [Size and ratio limits](ExtractionSafety.md#size-and-ratio-limits) and
  [The limit of 10,000 entries](ExtractionSafety.md#the-limit-of-10000-entries).
- It checks the CRC-32 of each entry that carries one, and the authentication code of an AES entry over all of its encrypted
  data, before it decrypts the entry.
- An archive with an unencrypted file entry is refused. So is one with data before or after it, such as a self-extracting
  archive.
- A failed call, such as one with a wrong password, or a changed or too large entry, removes every file and folder that it
  created. But a file that it already replaced with `overwrite: true` cannot be restored, and nothing is deleted through a
  link in the destination. See [When an extraction fails](ExtractionSafety.md#when-an-extraction-fails).
- It fails for a [link or junction below the destination](ExtractionSafety.md#links-below-the-destination), but a link that
  another program makes between the last check and the write is not detected.
- It fails when two entries would extract to one file, by their
  [names](ExtractionSafety.md#duplicate-entry-names) or by an
  [alias](ExtractionSafety.md#two-entries-that-reach-one-file), and for a
  [name that leaves the destination](ExtractionSafety.md#names-that-leave-the-destination).

## A path that names a pipe

A path can name a pipe of another program, such as `\\.\pipe\name` or
`\\server\pipe\name`, and Windows can connect to that program as soon as
something asks for the file. Archives, source files, source folders and
destinations: a path that names a pipe is refused before anything is read or
written. Each item of `sourceFilePathsCsv` counts too.
