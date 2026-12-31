# Hash

[Find a method](../../../CrossReference.md#filewatchutils-hash) · [Exact signatures](../README.md#hash) · [All pages](README.md)

Find out if a file is the same as before, or the same as another file.

**For every method on this page**

- `true` means that the hash was made. The methods never throw.
- The file is read as a stream and is never whole in memory, so large files are safe.
- On Windows, a path that a normal Windows path cannot say, such as `job.csv.`, is refused. See
  [Names that a normal Windows path cannot say](Actions.md#names-that-a-normal-windows-path-cannot-say). A
  [path that names a pipe](Actions.md#a-path-that-names-a-pipe) is refused too.

**On this page:** [ComputeFileHashSha256](#computefilehashsha256) · [ComputeFileHash](#computefilehash) · [AreFilesIdenticalByHash](#arefilesidenticalbyhash)

## ComputeFileHashSha256

Gives the SHA-256 hash of a file, as hexadecimal text in lower case.

**In:** path

**Out:** hashHex

**Example.** The automation skips an input file that did not change since the last run.

```csharp
bool ok = fw.ComputeFileHashSha256(inputPath, out string currentHash, out string message);

if (ok && currentHash == previouslyStoredHash)
{
    // Unchanged since last run - safe to skip reprocessing.
}
```

## ComputeFileHash

Gives the hash of a file with the algorithm that you name. It is for older systems that need a certain one.

**In:** path, algorithmName: `SHA256`, `SHA1`, `MD5`, `SHA384` or `SHA512`, in upper or lower case

**Out:** hashHex

**Example.** An older system compares files by their MD5 hash.

```csharp
// Prefer ComputeFileHashSha256 unless something else specifically
// requires a different algorithm.
bool ok = fw.ComputeFileHash(path, "MD5", out string hashHex, out string message);
```

**Limits**

- **MD5 and SHA1 are for compatibility only.** Different files with the same MD5 or SHA1 hash can be made on purpose. Do not use them for a security
  decision, such as whether a file is unchanged or comes from a trusted sender: use SHA256.
- Another name than the five above is refused.

## AreFilesIdenticalByHash

Compares two files by their SHA-256 hashes.

**In:** pathA, pathB

**Out:** identical

**Example.** The automation skips a file that was delivered twice.

```csharp
bool ok = fw.AreFilesIdenticalByHash(candidatePath, alreadyProcessedPath, out bool identical, out string message);

if (!ok)
{
    // Could not compare: a file is missing or cannot be read.
    Logger.Error(message);
}
else if (identical)
{
    // Same content - skip, this is a duplicate delivery.
}
```

**Limits**

- **`true` means that the check worked, and not that the files are the same.** The answer is in `identical`.
- **After `false`, `identical` is also `false`,** and that means nothing. Look at the result first.
