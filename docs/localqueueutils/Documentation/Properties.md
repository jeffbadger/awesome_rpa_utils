# Properties

[Cross-reference](../../../CrossReference.md#localqueueutils) · [Exact signatures](../README.md) · [All pages](README.md)

**On this page:** [MaximumImportFileBytes](#maximumimportfilebytes) · [MaximumImportFileCount](#maximumimportfilecount) · [MaximumPayloadCharacters](#maximumpayloadcharacters)

## MaximumImportFileBytes

Gets or sets the largest file, in bytes, that `ImportFiles` copies.

**Example.**

```csharp
queue.MaximumImportFileBytes = 5242880;
```

**Limits**

- `0` (the initial value) means the default of 1,073,741,824 (1 GiB); a negative number means no limit.
- If any source exceeds the byte limit at preflight, the import adds nothing. A file that grows beyond the limit during copying is refused, but earlier items remain.

## MaximumImportFileCount

Gets or sets the most files that one `ImportFiles` or `AddFileReferences` call may add.

**Example.**

```csharp
queue.MaximumImportFileCount = 100;
```

**Limits**

- `0` (the initial value) means the default of 10,000; a negative number means no limit.
- Both file methods count matches before adding any. Exceeding the count limit adds nothing.

## MaximumPayloadCharacters

Gets or sets the most characters of one payload (with its business key) or one result.

**Example.**

```csharp
queue.MaximumPayloadCharacters = 1000000;
```

**Limits**

- `0` (the initial value) means the default of 4,000,000; a negative number means no limit.
- Lowering the limit can leave existing ready items too large to take. Changing the setting deletes nothing.
- The limit applies to JSON payload text plus its business key, each array element, each nonblank line after JSON encoding, and result JSON. An over-limit input is refused before writing.
- Existing item files may occupy 12 bytes per allowed character plus 1 MB. Larger files stay in place. Raise the limit to process them.
