# Inspect an archive

[Find a method](../../../CrossReference.md#archiveutils-inspect) · [Exact signatures](../README.md#inspect) · [All pages](README.md)

Look at what is in an archive before you extract it.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- Nothing is extracted, and no password is needed.
- The sizes are the ones that the archive declares. An archive can lie about them: the extract methods
  [count the real bytes](ExtractionSafety.md#size-and-ratio-limits).
- [A path that names a pipe](CreateExtract.md#a-path-that-names-a-pipe) is refused.

**On this page:** [ListArchiveContentsJson](#listarchivecontentsjson) · [TryGetArchiveMetadata](#trygetarchivemetadata)

## ListArchiveContentsJson

Lists every entry of an archive as a JSON array, without extracting anything.

**In:** archivePath

**Out:** json, an array of [`ArchiveEntryInfo`](../README.md#archiveentryinfo)

**Example.** The automation looks before it extracts.

```csharp
bool ok = az.ListArchiveContentsJson(intakeZipPath, out string json, out string message);

if (ok)
{
    // Parse json (an array of ArchiveEntryInfo) with Pega's built-in JSON methods
    // to inspect FullName/Length/CompressedLength/Crc32/IsEncrypted/IsDirectory
    // for every entry before committing to an extraction.
}
```

**Limits**

- **A folder can be missing from the list.** Some ZIP tools write no entries for folders. `IsDirectory` is `true` only for an
  entry that is really in the archive, not for a folder that only the path of a file implies.
- It also lists the entries of an archive that every extract method refuses, such as one with
  [duplicate names](ExtractionSafety.md#duplicate-entry-names) or unsafe names.
- `FullName` is the exact name, as in the archive. It is not escaped or shortened as the names in `message` are.

## TryGetArchiveMetadata

Gives a summary of an archive: the number of entries, the total sizes, and if any entry is encrypted.

**In:** archivePath

**Out:** entryCount, totalUncompressedBytes, totalCompressedBytes, hasEncryptedEntries

**Example.** A quick summary, without walking through every entry yourself.

```csharp
bool ok = az.TryGetArchiveMetadata(intakeZipPath, out int entryCount, out long totalUncompressedBytes,
    out long totalCompressedBytes, out bool hasEncryptedEntries, out string message);

if (!ok)
{
    // The archive could not be read. The other outputs say nothing.
}
else if (hasEncryptedEntries)
{
    // The other extraction methods cannot open an encrypted archive. If you
    // have the password, use ExtractArchiveWithPassword (ZipCrypto entries
    // also need allowLegacyZipCrypto: true). Otherwise route it to manual
    // handling.
}
```
