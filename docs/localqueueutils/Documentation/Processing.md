# Processing and recovery

[Cross-reference](../../../CrossReference.md#localqueueutils) · [Exact signatures](../README.md) · [All pages](README.md)

Drive a loop from `TryTakeNext`:

```text
TryTakeNext
  itemAvailable = false -> check message for skipped work before finishing
  itemAvailable = true  -> process payload
      success           -> CompleteItem
      temporary failure -> RetryItem
      invalid input     -> RejectItem
```

Use a queue that this component has created or opened. Check the Boolean result and `message` after each call.

**On this page:** [TryTakeNext](#trytakenext) · [RenewLease](#renewlease) · [CompleteItem](#completeitem) · [RetryItem](#retryitem) · [RejectItem](#rejectitem) · [GetCounts](#getcounts) · [GetItem](#getitem) · [RecoverExpiredLeases](#recoverexpiredleases) · [RetryRejectedItem](#retryrejecteditem)

## TryTakeNext

Leases the next item.

**In:** queuePath [leaseSeconds = 300]

**Out:** itemAvailable, itemId, payloadJson, storedFilePath, attempt, leaseToken, leaseExpiresUtc

**Example.**

```csharp
queue.TryTakeNext(queuePath, out var itemAvailable, out var itemId, out var payloadJson, out var storedFilePath, out var attempt, out var leaseToken, out var leaseExpiresUtc, out var message);
```

**Limits**

- **`itemAvailable == false` can mean oversized items remain in `ready`.** Check `message` before ending the worker loop. Recovery runs before selection.
- **Selection is deterministic.** Work is selected by priority (100 highest), availability time, creation time, then item ID.
- **Processing is at least once, not exactly once.** Every in-progress mutation requires the opaque lease token returned by `TryTakeNext`. An expired lease consumes the attempt already started. Verify external state before repeating side effects.
- Skipped oversized files stay in place. The worker takes the next eligible item and reports oversized files in `message`. Raise `MaximumPayloadCharacters` to process them.
- **Use one component from one thread.** Opening and closing queues is safe from several threads, but two threads that call `TryTakeNext` on the same queue can meet on one item, and one call then fails.
- **An item file that another program changed is not trusted.** The ID in it must match its file name, its stored file must be its own imported file, `Attempt` must not be negative or 2147483647, and `MaximumAttempts` must be at least 1. `TryTakeNext` moves an item that fails to `corrupt` and does not hand it out. `RecoverExpiredLeases` and the `businessKey` check of `AddJson` move an item with a wrong ID or wrong numbers there too. The lease methods and `RetryRejectedItem` return `False` and leave the file where it is. The cleanup removes such an item file, but no file that is not the item's own.
- **A lease that ends more than 24 hours from now counts as expired** (with 5 minutes of tolerance), because the longest lease is 86400 seconds. If the clock of the computer is set back, a long lease can therefore end early, and the item is taken again.
- **For an imported item, use `storedFilePath`.** It is checked. The path inside `payloadJson` is not.
- `leaseSeconds` ranges from 1 to 86400.
- If `GetCounts` still reports ready items, inspect `message` for skipped files.
- Use a queue opened by this component.

## RenewLease

Extends a valid in-progress lease.

**In:** queuePath, itemId, leaseToken [leaseSeconds = 300]

**Out:** leaseExpiresUtc

**Example.**

```csharp
queue.RenewLease(queuePath, itemId, leaseToken, out var leaseExpiresUtc, out var message);
```

**Limits**

- Renew before expiry during long operations.
- **Processing is at least once, not exactly once.** Every in-progress mutation requires the opaque lease token returned by `TryTakeNext`. An expired lease consumes the attempt already started. Verify external state before repeating side effects.
- An oversized item file stays in place and the call returns `false`. Raise `MaximumPayloadCharacters` to read it.
- An ID that differs from the filename or invalid attempt counts cause `false` and leave the file where it is.
- **A lease that ends more than 24 hours from now counts as expired** (with 5 minutes of tolerance), because the longest lease is 86400 seconds. If the clock of the computer is set back, a long lease can therefore end early, and the item is taken again.
- `leaseSeconds` ranges from 1 to 86400.
- Use a queue opened by this component.

## CompleteItem

Completes a leased item and optionally records result JSON.

**In:** queuePath, itemId, leaseToken [resultJson = null]

**Out:** nothing

**Example.**

```csharp
queue.CompleteItem(queuePath, itemId, leaseToken, out var message);
```

**Limits**

- **Processing is at least once, not exactly once.** Every in-progress mutation requires the opaque lease token returned by `TryTakeNext`. An expired lease consumes the attempt already started. Verify external state before repeating side effects.
- An oversized item file stays in place and the call returns `false`. Raise `MaximumPayloadCharacters` to read it.
- An ID that differs from the filename or invalid attempt counts cause `false` and leave the file where it is.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- A result exceeding `MaximumPayloadCharacters` is refused before the item changes state.
- Use a queue opened by this component.

## RetryItem

Retries/delays failed work or rejects it after its attempt limit.

**In:** queuePath, itemId, leaseToken, errorMessage [delaySeconds = 0]

**Out:** willRetry, rejected

**Example.**

```csharp
queue.RetryItem(queuePath, itemId, leaseToken, "Service unavailable", out var willRetry, out var rejected, out var message);
```

**Limits**

- **Processing is at least once, not exactly once.** Every in-progress mutation requires the opaque lease token returned by `TryTakeNext`. An expired lease consumes the attempt already started. Verify external state before repeating side effects.
- An oversized item file stays in place and the call returns `false`. Raise `MaximumPayloadCharacters` to read it.
- An ID that differs from the filename or invalid attempt counts cause `false` and leave the file where it is.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- `delaySeconds` must be zero or greater.
- Use a queue opened by this component.

## RejectItem

Immediately rejects a leased item with a reason.

**In:** queuePath, itemId, leaseToken, reason

**Out:** nothing

**Example.**

```csharp
queue.RejectItem(queuePath, itemId, leaseToken, "Missing invoice number", out var message);
```

**Limits**

- **Processing is at least once, not exactly once.** Every in-progress mutation requires the opaque lease token returned by `TryTakeNext`. An expired lease consumes the attempt already started. Verify external state before repeating side effects.
- An oversized item file stays in place and the call returns `false`. Raise `MaximumPayloadCharacters` to read it.
- An ID that differs from the filename or invalid attempt counts cause `false` and leave the file where it is.
- **Payloads are stored in plain text.** Payloads, results, error texts, business keys and imported files are plain files beneath `%LOCALAPPDATA%\AwesomeRpaUtils\Queues`. Every program that runs as the same Windows user can read and change them. Do not put passwords, tokens or personal data in them.
- Use a queue opened by this component.

## GetCounts

Returns scalar counts for every queue state.

**In:** queuePath

**Out:** ready, delayed, inProgress, completed, rejected, corrupt

**Example.**

```csharp
queue.GetCounts(queuePath, out var ready, out var delayed, out var inProgress, out var completed, out var rejected, out var corrupt, out var message);
```

**Limits**

- Use the state counts to decide whether the parent Robot Manager work succeeds, fails or needs review. Report rejected-item details through the parent work.
- Counts include oversized files that the worker cannot take.
- Use a queue opened by this component.

## GetItem

Returns one item's state and JSON metadata; not found is normal.

**In:** queuePath, itemId

**Out:** found, state, itemJson

**Example.**

```csharp
queue.GetItem(queuePath, itemId, out var found, out var state, out var itemJson, out var message);
```

**Limits**

- A missing item returns `true` with `found == false`.
- An oversized item file stays in place and the call returns `false`. Raise `MaximumPayloadCharacters` to read it.
- Use a queue opened by this component.

## RecoverExpiredLeases

Recovers expired work, rejecting items whose attempts are exhausted.

**In:** queuePath

**Out:** recoveredCount, rejectedCount

**Example.** On startup, recover expired work before resuming the worker loop.

```csharp
queue.RecoverExpiredLeases(queuePath, out var recoveredCount, out var rejectedCount, out var message);
```

**Limits**

- Oversized in-progress files stay in place. Recovery continues and `true` with text in `message` reports the skipped files.
- An item with an ID that differs from its filename, a negative or maximum Int32 attempt count, or fewer than one maximum attempt moves to `corrupt` during the scan.
- Use a queue opened by this component.

## RetryRejectedItem

Returns rejected work to ready or delayed state.

**In:** queuePath, itemId, resetAttemptCount [delaySeconds = 0]

**Out:** nothing

**Example.**

```csharp
queue.RetryRejectedItem(queuePath, itemId, true, out var message);
```

**Limits**

- With `resetAttemptCount == false`, the previous attempts still count. The next failure can reject the item again.
- An oversized item file stays in place and the call returns `false`. Raise `MaximumPayloadCharacters` to read it.
- An ID that differs from the filename or invalid attempt counts cause `false` and leave the file where it is.
- `delaySeconds` must be zero or greater.
- Use a queue opened by this component.
