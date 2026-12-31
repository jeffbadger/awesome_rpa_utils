# Setup and lifetime

[Cross-reference](../../../CrossReference.md#localqueueutils) · [Exact signatures](../README.md) · [All pages](README.md)

**On this page:** [CreateQueue](#createqueue) · [OpenQueue](#openqueue) · [ValidateQueue](#validatequeue)

## CreateQueue

Creates/reopens a queue and acquires its exclusive process lock.

**In:** queueName, lifetime, runId

**Out:** queuePath, alreadyExisted

**Example.** Use the Robot Manager work ID to reopen the same run after a restart.

```csharp
queue.CreateQueue("invoice-import", QueueLifetime.Run, robotManagerWorkId, out var queuePath, out var alreadyExisted, out var message);
```

**Limits**

- Replace a colon or slash in a work ID before creating the queue.
- **Only one component/process may own a queue.** A second open returns `False` with an ownership message. Disposal releases the OS file lock.
- **`runId` only identifies `Run`-lifetime queues.** It is part of a `Run` queue's storage path and is enforced on reopen. A `Persistent` queue's identity is its `queueName` alone; `runId` is ignored, so later, unrelated runs can reopen it with a different (or omitted) `runId`.
- **UNC paths and arbitrary queue roots are rejected.** Storage remains beneath the component's per-user LocalApplicationData root.
- **`queueName` and `runId` must be plain names** of at most 100 characters. These are refused: `" < > | : * ? / \`, control characters, a dot or space at the end, and Windows device names (`CON`, `NUL`, `COM1`, also with an extension). Open an older queue that has such a name with `OpenQueue` and its path.
- **A queue folder must be a real folder.** A queue folder or a state folder that is a link or junction is refused. To keep queues on another drive, redirect the `Queues` folder itself, or a folder above it.
- Calling `CreateQueue` again for the same run reopens its existing disk state. Use `QueueLifetime.Persistent` and a null `runId` only when later unrelated runs must continue the same local backlog. Keep the component alive while using the queue; disposing it releases the exclusive ownership lock.

## OpenQueue

Opens and exclusively locks an existing queue.

**In:** queuePath

**Out:** nothing

**Example.**

```csharp
queue.OpenQueue(queuePath, out var message);
```

**Limits**

- **Only one component/process may own a queue.** A second open returns `False` with an ownership message. Disposal releases the OS file lock.
- **UNC paths and arbitrary queue roots are rejected.** Storage remains beneath the component's per-user LocalApplicationData root.
- **`OpenQueue` can open an older queue whose name `CreateQueue` now refuses.** `CreateQueue` refuses a `queueName` or `runId` with `" < > | : * ? / \`, control characters, a dot or space at the end, or a Windows device name such as `CON`; give `OpenQueue` the path of such a queue.
- **A queue folder must be a real folder.** A queue folder or a state folder that is a link or junction is refused. To keep queues on another drive, redirect the `Queues` folder itself, or a folder above it.

## ValidateQueue

Validates a queue and returns a JSON report without locking it.

**In:** queuePath

**Out:** reportJson

**Example.**

```csharp
queue.ValidateQueue(queuePath, out var reportJson, out var message);
```

**Limits**

- The report counts files without inspecting their contents. Success produces `valid: true`; an invalid queue returns `false` with no report.
- `itemsAboveSizeLimit` counts item files over the current read limit. It does not prove the remaining items are usable.
