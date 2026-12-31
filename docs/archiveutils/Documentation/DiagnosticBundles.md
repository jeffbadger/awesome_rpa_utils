# Diagnostic bundles

[Find a method](../../../CrossReference.md#archiveutils-diagnostic-bundles) · [Exact signatures](../README.md#diagnostic-bundles) · [All pages](README.md)

Put the logs and the evidence of a failure in one ZIP archive.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- `sourceFilePathsCsv` has the paths of the files, with commas between them. If one of them does not exist, no bundle is made.
- [A path that names a pipe](CreateExtract.md#a-path-that-names-a-pipe) is refused.

**On this page:** [CreateDiagnosticBundle](#creatediagnosticbundle) · [CreateDiagnosticBundleSimple](#creatediagnosticbundlesimple)

## CreateDiagnosticBundle

Zips a list of files. If you give a text, it is added as the entry `manifest.txt`.

**In:** sourceFilePathsCsv, outputArchivePath, overwrite, manifestText

**Example.** The automation bundles logs and evidence after a failure, with a summary.

```csharp
string filesCsv = $"{logPath},{screenshotPath},{configPath}";
bool ok = az.CreateDiagnosticBundle(filesCsv, bundlePath, overwrite: false,
    manifestText: "Robot XYZ failed at step 4: invoice total mismatch.", out string message);
```

The bundle is built in a temp file and renamed into place once it is complete, as with
[`CreateArchive`](CreateExtract.md#createarchive).

**Limits**

- Two files with the same file name are both kept: the second one gets a number. For example, of two logs `run.log` from
  different machines, the second is stored as `run_2.log`.
- The list is split at each comma. So a path with a comma in it cannot be used.
- **When `manifestText` is given, `manifest.txt` is reserved for the manifest.** A source file named `manifest.txt` (in any
  case) gets a numeric suffix (such as `manifest_2.txt`), so both are kept and can be extracted. When `manifestText` is empty
  or `null`, the source file keeps its name.
- A source file whose name looks like a Windows short name (such as `backup~1.txt`) next to another file is still refused on
  extraction. See [Duplicate entry names](ExtractionSafety.md#duplicate-entry-names).

## CreateDiagnosticBundleSimple

The same as `CreateDiagnosticBundle`, with a file name that has the date and time, and without a manifest.

**In:** sourceFilePathsCsv, outputDirectoryPath

**Out:** createdArchivePath

**Example.** The component names the bundle for you.

```csharp
bool ok = az.CreateDiagnosticBundleSimple(filesCsv, evidenceDirectory, out string createdArchivePath, out string message);

// createdArchivePath is evidenceDirectory + "diagnostic-bundle-20260901-143022.zip"
```

**Limits**

- The time in the file name is UTC, not your local time.
- **A second bundle in the same second and the same folder fails**, because an existing file is not replaced.
- The folder `outputDirectoryPath` must exist.
- Two files with the same file name are both kept: the second one gets a number, such as `run_2.log`.
- The list is split at each comma. So a path with a comma in it cannot be used.
