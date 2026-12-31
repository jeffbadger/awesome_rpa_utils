# Update and merge

[Find a method](../../../CrossReference.md#archiveutils) · [Exact signatures](../README.md#update-existing-archive) · [All pages](README.md)

Change the entries of an archive that exists, or make one archive from two.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why, and the archive is not changed.
- The work is done on a temp file, which replaces the archive only once it is complete. So a reader never sees a partially
  written archive.
- The name of an entry is its exact path in the archive, with its case, as
  [`ListArchiveContentsJson`](Inspect.md#listarchivecontentsjson) gives it.
- To prevent duplicate-name errors on extraction, `AddOrReplaceFilesInArchive`, `RenameArchiveEntry` and `MergeArchives`
  compare file names with the same rule as [Duplicate entry names](ExtractionSafety.md#duplicate-entry-names) (ignoring
  case, `\` vs `/`, `./`, trailing dots/spaces and Windows-illegal characters). A name that looks like a Windows short name
  (such as `backup~1.txt`) next to another file in the same folder is still refused on extraction.
- [A path that names a pipe](CreateExtract.md#a-path-that-names-a-pipe) is refused.

**On this page:** [AddOrReplaceFilesInArchive](#addorreplacefilesinarchive) · [RemoveArchiveEntry](#removearchiveentry) · [RenameArchiveEntry](#renamearchiveentry) · [MergeArchives](#mergearchives)

## Updating an encrypted archive

Before adding, replacing, removing or renaming a file, ArchiveUtils checks the files that will stay.
If either condition below applies, the method returns `false`, names the file in `message` and leaves the archive unchanged.

- **A ZipCrypto file uses a data descriptor.** Rewriting the archive can change how a reader checks the password.
  Even the correct password can then fail. This affects every ZipCrypto file made by `CreateEncryptedArchive`.
- **An encrypted file is empty.** Rewriting it can discard the encryption data and prevent extraction of the archive.
  This applies to AES too. An empty folder is fine.

AES files with content and nonempty ZipCrypto files without a data descriptor can stay.
The same rules apply on .NET 8 and .NET 10, even for an append that used to work on .NET 10.

If the change is refused, extract the original with a tool that supports its encryption, change the files,
then [create a new AES archive](CreateExtract.md#createencryptedarchive). Keep the original until you verify the new copy.

## AddOrReplaceFilesInArchive

Adds files to an archive that exists. An entry with the same name is replaced.

**In:** archivePath, sourceFilePathsCsv, entryNamesCsv

- `sourceFilePathsCsv`: the paths of the files, with commas between them.
- `entryNamesCsv`: the name in the archive for each file, in the same order. When it is empty, each file gets its own file
  name, at the top of the archive. An empty item does the same for one file.

**Example.** The automation adds a report and a log to the archive of a case. The report goes to a subfolder.

```csharp
bool ok = az.AddOrReplaceFilesInArchive(caseZipPath, $"{reportPath},{logPath}",
    "reports/summary.pdf,run.log", out string message);
```

**Limits**

- It refuses changes that could damage [encrypted files that stay in the archive](#updating-an-encrypted-archive).
- **It always replaces an entry with the same name.** There is no separate "add" and "replace".
- `entryNamesCsv` must have as many items as `sourceFilePathsCsv`, or be empty. Otherwise the call fails.
- The lists are split at each comma. So a path or a name with a comma in it cannot be used.
- When `entryNamesCsv` is empty and two files of the call have the same file name, the second one gets a number, such as
  `log_2.txt`. This is only for the files of one call: an entry that was already in the archive is replaced.
- When you give two names in one call that extract to the same file (for example `a.txt` and `A.txt`), the last file wins.
- A name that starts with `/` or `\` (also a UNC path), that has a drive such as `C:` (on every operating system), or that
  has a `..` segment fails, and the archive is not changed.
- **Any existing file entry that extracts to the same file is replaced and takes the new name.** For example, adding `a.txt`
  when the archive has `A.txt` removes `A.txt` and stores the new file as `a.txt`, so the archive never keeps both. Folder
  entries ending in `/` keep exact-name matching.
- In an archive with a password, the new entry is not encrypted, and
  [`ExtractArchiveWithPassword`](CreateExtract.md#extractarchivewithpassword) then refuses the archive.

## RemoveArchiveEntry

Removes one entry from an archive.

**In:** archivePath, entryFullName

**Example.** The automation removes a temporary file from an archive before it sends it.

```csharp
bool ok = az.RemoveArchiveEntry(caseZipPath, "work/draft.docx", out string message);
if (!ok)
{
    // Also when the archive has no entry with that name.
}
```

**Limits**

- It refuses changes that could damage [encrypted files that stay in the archive](#updating-an-encrypted-archive).

## RenameArchiveEntry

Renames one entry of an archive. Its content and its time stay the same.

**In:** archivePath, entryFullName, newEntryName

**Example.** The automation gives a scan the number of its invoice.

```csharp
bool ok = az.RenameArchiveEntry(caseZipPath, "scans/scan001.pdf", $"scans/{invoiceNumber}.pdf", out string message);
```

**Limits**

- It refuses changes that could damage [encrypted files that stay in the archive](#updating-an-encrypted-archive).
- It fails, names the existing entry, and leaves the archive unchanged when the new name is already taken or extracts to the
  same file as another entry (for example renaming `other.txt` to `a.txt` when `A.txt` exists). Changing only the case of the
  entry itself (`A.txt` to `a.txt`) still works, and an archive that already contains such duplicates can still be repaired
  with `RenameArchiveEntry` or `RemoveArchiveEntry`.
- **The default limits apply, and no overload can raise them.** The declared size (1 GiB) and ratio (100:1) are checked before
  the entry is read, and the real bytes are counted. An entry above a limit fails, and the archive is not changed.
  **Behavior change:** renaming an entry above 1 GiB or 100:1, such as a very repetitive log, worked in earlier versions.
- The entry is copied through a temp file, so there are no extra copies in memory. But it still uses memory up to its own
  size, because `System.IO.Compression` keeps a changed entry in memory.
- The entry is compressed again, always with `CompressionLevel.Optimal`, because .NET gives no way to read its original
  level. The content is identical. Only the size in the archive can shift slightly.
- A new name that starts with `/` or `\` (also a UNC path), that has a drive such as `C:` (on every operating system), or
  that has a `..` segment fails, and the archive is not changed. The old name is not checked, so that you can repair a bad
  archive.
- **It refuses an encrypted source entry**, including a folder. The archive stays unchanged.

## MergeArchives

Makes a new archive with every entry of two archives. The entries of the first one come first.

**In:** firstArchivePath, secondArchivePath, outputArchivePath, overwrite

**Example.** The automation joins the archives of the morning and the afternoon.

```csharp
bool ok = az.MergeArchives(morningZipPath, afternoonZipPath, dayZipPath, overwrite: false, out string message);
```

**Limits**

- A file name that is already used—or that extracts to the same file as an earlier entry (for example `A.txt` and `a.txt`,
  or `a/b.txt` and `a\b.txt`)—gets a number, such as `a_2.txt`, so both files are kept and can be extracted. Folder entries
  ending in `/` keep exact-name comparison, so `Data/` and `data/` do not create `data_2/`.
  [`CreateDiagnosticBundle`](DiagnosticBundles.md#creatediagnosticbundle) uses the same numbering convention.
- It never changes the two archives: it always builds a third one. Only when `outputArchivePath` is the path of one of them,
  with `overwrite: true`, the result replaces that one.
- **The names of the entries are copied as they are**, also an unsafe name with `..` or a drive, which
  `AddOrReplaceFilesInArchive` would refuse.
- **It refuses encrypted files in either archive.** The output stays unchanged. Empty encrypted folders are allowed.
- The [limits against zip bombs](ExtractionSafety.md#size-and-ratio-limits) are not applied here.
