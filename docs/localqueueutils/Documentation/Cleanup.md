# Cleanup

[Cross-reference](../../../CrossReference.md#localqueueutils) · [Exact signatures](../README.md) · [All pages](README.md)

Use a queue that this component has created or opened. Check the Boolean result and `message` after each call.

**On this page:** [DeleteCompletedItems](#deletecompleteditems) · [DeleteRejectedItems](#deleterejecteditems) · [DeleteQueueIfEmpty](#deletequeueifempty) · [DeleteQueue](#deletequeue)

## DeleteCompletedItems

Deletes old completed metadata and associated imported files.

**In:** queuePath, olderThanDays

**Out:** removedCount

**Example.**

```csharp
queue.DeleteCompletedItems(queuePath, 30, out var removedCount, out var message);
```

**Limits**

- An oversized eligible item file is removed without being read.
- **One bad file does not stop the cleanup.** `DeleteCompletedItems` and `DeleteRejectedItems` move an item file that they cannot read to `corrupt` and go on. When a file cannot be deleted, they remove the others and then return `False` with the first error; `removedCount` is still correct.
- Cleanup removes a changed item file, but deletes an imported file only when it belongs to that item.
- **Imported and referenced files have different ownership.** Cleanup removes files copied by `ImportFiles`; it never deletes external files added through `AddFileReferences`.
- `olderThanDays` must be zero or greater.
- Use a queue opened by this component.

## DeleteRejectedItems

Deletes old rejected metadata and associated imported files.

**In:** queuePath, olderThanDays

**Out:** removedCount

**Example.**

```csharp
queue.DeleteRejectedItems(queuePath, 30, out var removedCount, out var message);
```

**Limits**

- An oversized eligible item file is removed without being read.
- **One bad file does not stop the cleanup.** `DeleteCompletedItems` and `DeleteRejectedItems` move an item file that they cannot read to `corrupt` and go on. When a file cannot be deleted, they remove the others and then return `False` with the first error; `removedCount` is still correct.
- Cleanup removes a changed item file, but deletes an imported file only when it belongs to that item.
- **Imported and referenced files have different ownership.** Cleanup removes files copied by `ImportFiles`; it never deletes external files added through `AddFileReferences`.
- `olderThanDays` must be zero or greater.
- Use a queue opened by this component.

## DeleteQueueIfEmpty

Deletes only a completely empty queue.

**In:** queuePath

**Out:** deleted

**Example.**

```csharp
queue.DeleteQueueIfEmpty(queuePath, out var deleted, out var message);
```

**Limits**

- A non-empty queue returns `true` with `deleted == false`. Completed and rejected items count, as do remaining queue-owned files.
- **Destructive cleanup is explicit.** `DeleteQueue` refuses a non-empty queue unless `confirmDeleteNonEmpty` is `True`. `DeleteQueueIfEmpty` is safer for routine cleanup.
- **Imported and referenced files have different ownership.** Cleanup removes files copied by `ImportFiles`; it never deletes external files added through `AddFileReferences`.
- Use a queue opened by this component.

## DeleteQueue

Deletes the queue; non-empty deletion requires explicit confirmation.

**In:** queuePath, confirmDeleteNonEmpty

**Out:** deleted, deletedItemCount

**Example.**

```csharp
queue.DeleteQueue(queuePath, true, out var deleted, out var deletedItemCount, out var message);
```

**Limits**

- **Destructive cleanup is explicit.** `DeleteQueue` refuses a non-empty queue unless `confirmDeleteNonEmpty` is `True`. `DeleteQueueIfEmpty` is safer for routine cleanup.
- **Imported and referenced files have different ownership.** Cleanup removes files copied by `ImportFiles`; it never deletes external files added through `AddFileReferences`.
- Use a queue opened by this component.
