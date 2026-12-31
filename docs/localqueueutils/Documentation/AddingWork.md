# Adding work

[Cross-reference](../../../CrossReference.md#localqueueutils) · [Exact signatures](../README.md) · [All pages](README.md)

Use a queue that this component has created or opened. Check the Boolean result and `message` after each call.

**On this page:** [AddJson](#addjson) · [AddJsonArray](#addjsonarray) · [AddLines](#addlines) · [AddFileReferences](#addfilereferences) · [ImportFiles](#importfiles)

## AddJson

Adds one JSON value; an active duplicate business key returns the existing item.

**In:** queuePath, payloadJson [businessKey = null] [priority = 50] [delaySeconds = 0] [maximumAttempts = 3]

**Out:** itemId, duplicate

**Example.** Use a stable key for each invoice. If active work already has that key, `duplicate` is true and `itemId` identifies the existing item.

```csharp
queue.AddJson(queuePath, "{\"invoice\":42}", out var itemId, out var duplicate, out var message, businessKey: "invoice-42");
```

**Limits**

- The payload and its business key together must fit `MaximumPayloadCharacters`.
- A skipped item's key is unknown, so adding work can create a duplicate.
- **A business key is only checked against active work.** `AddJson`'s duplicate check only looks at `ready`, `delayed`, and `in-progress` items. Once an item completes or is rejected, adding the same `businessKey` again creates a new item rather than being reported as a duplicate.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- During the active-key scan, oversized files stay in place. If no readable duplicate is found, `true` with text in `message` reports the skipped files.
- An item with an ID that differs from its filename, a negative or maximum Int32 attempt count, or fewer than one maximum attempt moves to `corrupt` during the scan.
- `priority` ranges from 0 to 100. `maximumAttempts` must be at least 1.
- `delaySeconds` must be zero or greater.
- Use a queue opened by this component.

## AddJsonArray

Adds every array element as a separate work item.

**In:** queuePath, jsonArray [priority = 50] [delaySeconds = 0] [maximumAttempts = 3]

**Out:** addedCount

**Example.**

```csharp
queue.AddJsonArray(queuePath, responseArrayJson, out var addedCount, out var message);
```

**Limits**

- Sizes are checked before writing. A later write failure returns `false`; `addedCount` items remain queued.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- One oversized element prevents the whole batch from starting.
- `priority` ranges from 0 to 100. `maximumAttempts` must be at least 1.
- `delaySeconds` must be zero or greater.
- Pass the complete JSON array directly, without building a collection.
- Use a queue opened by this component.

## AddLines

Adds every non-empty line as a JSON-string work item.

**In:** queuePath, text [priority = 50] [maximumAttempts = 3]

**Out:** addedCount

**Example.**

```csharp
queue.AddLines(queuePath, "invoice-42\ninvoice-43", out var addedCount, out var message);
```

**Limits**

- Sizes are checked before writing. A later write failure returns `false`; `addedCount` items remain queued.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- The length of each line as a JSON string counts. One oversized line prevents the whole batch from starting.
- `priority` ranges from 0 to 100. `maximumAttempts` must be at least 1.
- Use a queue opened by this component.

## AddFileReferences

Adds matching file paths without copying, moving, or owning them.

**In:** queuePath, sourceDirectory, searchPattern, recursive [priority = 50] [maximumAttempts = 3]

**Out:** addedCount

**Example.**

```csharp
queue.AddFileReferences(queuePath, sourceDirectory, "*.csv", false, out var addedCount, out var message);
```

**Limits**

- `MaximumImportFileCount` caps the number of matching files. The count limit is checked first. A later write failure leaves `addedCount` items queued.
- **A named pipe is not a file or a folder.** On Windows, a path can name a pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`, and already the question if it exists can connect to that program. `AddFileReferences` and `ImportFiles` return `False` when `sourceDirectory` names one.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- **Imports stay in `sourceDirectory`.** `ImportFiles` and `AddFileReferences` skip linked files and linked folders without an error, so `addedCount` can be lower than expected. A `searchPattern` with a folder part, such as `sub\*.csv`, is refused. If a subfolder cannot be read, the call fails and adds nothing.
- **Names that end in a dot or a space are skipped on Windows.** A normal path to a file `job.csv.` opens `job.csv`, so `ImportFiles` and `AddFileReferences` skip such a file or folder. The call returns `True`, and `message` names what was skipped.
- **Imported and referenced files have different ownership.** Cleanup removes files copied by `ImportFiles`; it never deletes external files added through `AddFileReferences`.
- `priority` ranges from 0 to 100. `maximumAttempts` must be at least 1.
- A referenced path remains external. Neither file method moves or deletes the source. The serialized path is not checked against `MaximumPayloadCharacters` when enqueued.
- Use a queue opened by this component.

## ImportFiles

Copies matching files into queue-owned storage and adds them as work.

**In:** queuePath, sourceDirectory, searchPattern, recursive [priority = 50] [maximumAttempts = 3]

**Out:** addedCount

**Example.**

```csharp
queue.ImportFiles(queuePath, sourceDirectory, "*.csv", false, out var addedCount, out var message);
```

**Limits**

- `MaximumImportFileCount` caps matches and `MaximumImportFileBytes` caps each source. Count and source sizes are checked first. A later copy, write failure leaves `addedCount` items queued. On Windows the copy retains the source's read-only attribute. Cleanup clears it on the copy only when deleting it.
- **A named pipe is not a file or a folder.** On Windows, a path can name a pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`, and already the question if it exists can connect to that program. `AddFileReferences` and `ImportFiles` return `False` when `sourceDirectory` names one.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- **Imports stay in `sourceDirectory`.** `ImportFiles` and `AddFileReferences` skip linked files and linked folders without an error, so `addedCount` can be lower than expected. A `searchPattern` with a folder part, such as `sub\*.csv`, is refused. If a subfolder cannot be read, the call fails and adds nothing.
- **Names that end in a dot or a space are skipped on Windows.** A normal path to a file `job.csv.` opens `job.csv`, so `ImportFiles` and `AddFileReferences` skip such a file or folder. The call returns `True`, and `message` names what was skipped.
- **Imported and referenced files have different ownership.** Cleanup removes files copied by `ImportFiles`; it never deletes external files added through `AddFileReferences`.
- `priority` ranges from 0 to 100. `maximumAttempts` must be at least 1.
- Neither file method moves or deletes the source. The serialized path is not checked against `MaximumPayloadCharacters` when enqueued.
- Use a queue opened by this component.

## A path that names a pipe

A path can name a pipe of another program, such as `\\.\pipe\name` or
`\\server\pipe\name`, and Windows can connect to that program as soon as
something asks for the file. `AddFileReferences` and `ImportFiles` return
`False` when `sourceDirectory` names one.
