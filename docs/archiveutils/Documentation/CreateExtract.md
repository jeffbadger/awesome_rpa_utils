# CreateExtract

## Zip a completed output directory

```csharp
az.CreateArchive(outputDirectory, archivePath, overwrite: false, includeBaseDirectory: false,
    normalizeTimestamps: false, normalizedTimestampUtcIso8601: null, out string message);
```

The archive is built to a temp file and only renamed into place once fully
written - a reader can never see a partially-written archive at
`archivePath`.

## Build a reproducible archive (same bytes every run)

```csharp
az.CreateArchive(sourceDirectory, archivePath, overwrite: true, includeBaseDirectory: false,
    normalizeTimestamps: true, normalizedTimestampUtcIso8601: "1980-01-01T00:00:00Z", out string message);
```

Every entry gets the same fixed timestamp instead of each file's own
last-write time, so re-running the same build produces byte-identical
output.

## Extract intake, protected against an oversized/malicious archive

```csharp
az.ExtractArchive(intakeZipPath, workingDirectory, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0,
    preserveTimestamps: true, out string message);

if (message != null)
{
    // Failed - message gives the reason, such as the entry and the limit it broke.
    // Every file and folder that the call created is removed.
}
```

An archive in which two file entries would extract to the same file (the
same name, or names that differ only in case, `\` vs `/`, `./`, trailing
dots or spaces) is also rejected, by every extraction method, even
`ExtractSingleFile` for an entry that is itself unique. The message names
both entries, and nothing is extracted. Use `ListArchiveContentsJson` to see
every entry of such an archive.

For the common case, `ExtractArchiveSimple` applies a 1 GiB / 100:1 default
(and the 10,000-entry limit below) without spelling out the limits explicitly:

```csharp
az.ExtractArchiveSimple(intakeZipPath, workingDirectory, overwrite: false, out string message);
```

## Extract an archive with more than 10,000 entries

`ExtractArchive`, `ExtractArchiveSimple` and `ExtractArchiveWithPassword`
reject an archive of more than 10,000 entries (files and folders together),
because many empty entries pass every size limit. Parent folders that have no
entry of their own count too: the archive may not create more than 10,000 files
and folders. Nothing is extracted, and the
message names the limit. If you expect a larger archive, use the
overload with `maxEntryCount`:

```csharp
az.ExtractArchive(intakeZipPath, workingDirectory, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0,
    maxEntryCount: 50_000, preserveTimestamps: true, out string message);

az.ExtractArchiveWithPassword(protectedZipPath, workingDirectory, password, overwrite: false,
    maxTotalExpandedSizeBytes: 500_000_000, maxCompressionRatio: 100.0,
    maxEntryCount: 50_000, out string message2);
```

`0` means the default limit (10,000 entries here, 1 GiB and 100:1 for the size
and ratio inputs). A negative value, such as `-1`, means no limit. An unset
Pega number is `0`, so it cannot turn a zip-bomb check off by mistake.

## Pull one known file out of an archive without extracting everything

```csharp
az.ExtractSingleFile(intakeZipPath, "invoices/2024-Q4.csv", workingDirectory,
    overwrite: false, maxExpandedSizeBytes: 50_000_000, maxCompressionRatio: 100.0, out string message);
```

`entryFullName` is the entry's exact path within the archive, as reported
by `ListArchiveContentsJson`. Like every extraction method, it rejects a
malicious entry name that tries to write outside `workingDirectory`. With
`overwrite: true`, an existing file keeps its old content if the entry
cannot be read.

## Pull the first file matching a pattern (name unknown in advance)

```csharp
az.ExtractFirstMatchingFile(intakeZipPath, "*.csv", workingDirectory, overwrite: false,
    maxExpandedSizeBytes: 50_000_000, maxCompressionRatio: 100.0,
    out string matchedEntryName, out string message);

// matchedEntryName tells you which entry was actually extracted.
```

