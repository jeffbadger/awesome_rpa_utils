# Validate an archive

[Find a method](../../../CrossReference.md#archiveutils-validate) · [Exact signatures](../README.md#validate) · [All pages](README.md)

Find out if the content of an archive is damaged, and if it needs a password.

> [!WARNING]
> **`true` means that the check ran, not that the archive is good.** The answer is in the other output: `allEntriesValid`,
> `json` or `hasEncryptedEntries`. When the result is `false`, the archive could not be read, and that output says nothing.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- Nothing is extracted, and an encrypted entry is never opened.
- [A path that names a pipe](CreateExtract.md#a-path-that-names-a-pipe) is refused.
- The two `ValidateArchiveCrc...` methods have [no limits against a zip bomb](#no-limits-against-a-zip-bomb).

**On this page:** [ValidateArchiveCrc](#validatearchivecrc) · [ValidateArchiveCrcJson](#validatearchivecrcjson) · [HasEncryptedEntries](#hasencryptedentries) · [No limits against a zip bomb](#no-limits-against-a-zip-bomb)

## ValidateArchiveCrc

Compares the content of every entry that is not encrypted with the CRC-32 that the archive declares for it.

**In:** archivePath

**Out:** allEntriesValid

**Example.** The automation confirms that an intake was not damaged in transit.

```csharp
bool ok = az.ValidateArchiveCrc(intakeZipPath, out bool allEntriesValid, out string message);

if (!ok)
{
    // The archive could not be read: message says why. allEntriesValid is
    // false here too, but nothing was compared.
}
else if (!allEntriesValid)
{
    // At least one entry's actual content doesn't match its declared
    // checksum - .NET never checks this automatically, so this call is the
    // only thing standing between a silently-corrupted export and the
    // automation treating it as good data.
}
```

**Limits**

- **`true` as the result means only that the check ran.** `allEntriesValid` has the answer. It is also `false` when the result
  is `false`, so look at the result first.
- **`allEntriesValid` is also `true` when encrypted entries were skipped**, also when every entry is encrypted. Use
  [`HasEncryptedEntries`](#hasencryptedentries) to know that, or `ValidateArchiveCrcJson` to see each one.
- The CRC-32 is computed from the content, and never taken from the archive. .NET does not compare it when it reads: a
  corrupted entry reads back silently, with no error. Each entry is read in small parts, never whole into memory.
- **It has no limit on size, ratio or number of entries.** A small archive that expands to a huge size can keep it busy for a
  very long time. See [No limits against a zip bomb](#no-limits-against-a-zip-bomb).

## ValidateArchiveCrcJson

The same as `ValidateArchiveCrc`, with the result of each file entry as JSON.

**In:** archivePath

**Out:** json, an array with `FullName`, `DeclaredCrc32`, `ComputedCrc32`, `IsValid` and `Status`

**Example.** The automation finds out exactly which entry failed.

```csharp
bool ok = az.ValidateArchiveCrcJson(intakeZipPath, out string json, out string message);

if (!ok)
{
    // The archive could not be read: message says why, and json is empty (null).
}
else
{
    // Parse json (an array of {FullName, DeclaredCrc32, ComputedCrc32, IsValid,
    // Status}) - Status is "Valid", "Mismatch", or "SkippedEncrypted". An
    // encrypted entry is never opened, so it's reported separately rather than
    // as a false "Mismatch".
}
```

**Limits**

- **`true` as the result means only that the check ran**, also when an entry is damaged. The answer is in `json`.
- **Look at `Status`, not only at `IsValid`.** An encrypted entry has `IsValid` `false` with the `Status`
  `SkippedEncrypted`: it was never opened, so it is not damaged as far as this method knows.
- The CRC-32 is computed from the content, and never taken from the archive. .NET does not compare it when it reads: a
  corrupted entry reads back silently, with no error. Each entry is read in small parts, never whole into memory.
- **It has no limit on size, ratio or number of entries.** A small archive that expands to a huge size can keep it busy for a
  very long time. See [No limits against a zip bomb](#no-limits-against-a-zip-bomb).
- Folder entries are not in the list.
- `FullName` is the exact name, as in the archive. It is not escaped or shortened as the names in `message` are.

## HasEncryptedEntries

Tells if an archive has an encrypted entry. It stops at the first one that it finds.

**In:** archivePath

**Out:** hasEncryptedEntries

**Example.** The automation finds out if an intake needs a password.

```csharp
bool ok = az.HasEncryptedEntries(intakeZipPath, out bool hasEncryptedEntries, out string message);

if (!ok)
{
    // The archive could not be read, so it is not known if it is encrypted.
}
else if (hasEncryptedEntries)
{
    // Detection only. The other extraction methods cannot open an encrypted
    // archive. If you have the password, use ExtractArchiveWithPassword
    // (ZipCrypto entries also need allowLegacyZipCrypto: true). Otherwise
    // route it to manual handling.
}
```

**Limits**

- **`true` as the result means only that the check ran.** `hasEncryptedEntries` has the answer. It is also `false` when the
  result is `false`, so look at the result first.
- It only detects. It has no input for a password, and it does not say if an entry uses AES or ZipCrypto. To open the archive,
  use [`ExtractArchiveWithPassword`](CreateExtract.md#extractarchivewithpassword).

## No limits against a zip bomb

`ValidateArchiveCrc` and `ValidateArchiveCrcJson` must read the whole content of every entry. Nothing is written to disk,
but they do not apply the [limits of the extract methods](ExtractionSafety.md#size-and-ratio-limits). For an archive from
another party, do one of these first:

- Extract the **whole** archive with limits, to a work folder. If that works, validate the archive before you use the files.
- If you do not want to extract the whole archive, also when you used `ExtractSingleFile` or `ExtractFirstMatchingFile`, look at the number of entries and the total size with
  [`TryGetArchiveMetadata`](Inspect.md#trygetarchivemetadata), and validate only when they are normal. The methods for a
  single file apply their limits only to that one entry, so their success says nothing about the other entries. This is a
  weaker check, because an archive can lie about its sizes.
