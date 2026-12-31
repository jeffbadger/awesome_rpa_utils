# Persistence

[Find a method](../../../CrossReference.md#statemachineutils-persistence) · [Exact signatures](../README.md#persistence) · [All pages](README.md)

Save the run on disk, so that a long-running flow can go on after a crash, a restart or a reboot.

Without persistence, a machine lives and dies with its component.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- **The context is saved as plain text.** Never put a password, a token or personal data in it.
- The saved run is in `%LOCALAPPDATA%\AwesomeRpaUtils\StateMachines\<machineName>\`: for one Windows user, on this machine.

**On this page:** [EnablePersistence](#enablepersistence) · [DisablePersistence](#disablepersistence) · [DiscardPersistedState](#discardpersistedstate) · [Written before it is applied](#written-before-it-is-applied) · [What is refused, and why](#what-is-refused-and-why) · [A refused run](#a-refused-run) · [Cautions for a saved run](#cautions-for-a-saved-run)

## EnablePersistence

Saves the state, the context and the history on disk from now on, and restores a saved run if there is one.

**In:** machineName

**Out:** statePath, the path of the saved file; restored, `true` when a saved run was restored

**Example.** The automation goes on where it stopped, or starts a new run.

```csharp
machine.LoadDefinitionJson(json, out string message);
machine.EnablePersistence("InvoiceWorker", out string statePath, out bool restored, out message);

machine.IsStarted(out bool started, out message);
if (!started) machine.Start(out string state, out message);     // fresh run
else          Log("resumed in " + machine.CurrentState);        // picked up where it stopped
```

What is saved: the current state, when it was entered, the context, and the history. `GetSecondsInState` keeps counting
from the original entry time. Entry times are kept to the millisecond, so `ElapsedMs` of `StateExited` is always a whole
number (a file with finer timestamps is read to the millisecond).

**Limits**

- Call it **after** the definition is loaded and **before** `Start`. After `Start` it is refused, because the saved run would
  be overwritten.
- **Set the context after this call.** A restore replaces the whole run, so context that you set before would be lost. When a
  saved run exists, the call is refused with a message and nothing is lost. Without a saved run, the earlier context is kept.
- **Store no secrets in the context.** It is on disk as plain text.
- **A run that ended stays ended.** A run in a final state is restored in that final state, so a restart does not begin a new
  run by itself. Call `Reset` to begin one: see the setup in [Working a queue](WorkingAQueue.md).
- **A restore raises no events**, because the machine does not move. Read `CurrentState` to see where it stopped.
- **A saved run of a different definition is refused**, and never silently resumed. `DiscardPersistedState` abandons it.
- While persistence is enabled, the definition is frozen: see [Changing a definition](Definition.md#changing-a-definition).
- **One owner for each saved machine.** A second component or process with the same `machineName` gets `false` ("already
  open"). `DisablePersistence` or `Dispose` releases it.
- `machineName` has at most 64 characters. Links and special names are refused, because they could write or delete files of
  another machine or another program: a machine folder or a lock file that is a link, a name that ends in a dot, a Windows
  device name (`CON`, `COM1`), and a short 8.3 name.
- **A saved file is untrusted input.** It must have all of its fields, the machine name that it was saved under, a well-formed
  history, and no more than the component itself would write, or the whole file is refused. See
  [What is refused, and why](#what-is-refused-and-why).
- From now on, each change is [written before it is applied](#written-before-it-is-applied). A change that would make the
  saved file larger than 64 MB is refused, because a restore refuses such a file. Then set a lower `MaximumHistoryEntries`,
  remove context values, or call `Reset`.
- Refused inside an event handler. From another thread, it waits until the running handlers are done.

## DisablePersistence

Stops saving, and releases the saved run for another owner. The saved file is kept, so a later `EnablePersistence` can
resume it. It does no harm when persistence is not enabled.

**In:** nothing

**Example.** The automation must change the definition, and that is not possible while persistence is enabled.

```csharp
machine.DisablePersistence(out string message);                // keeps the saved file; releases ownership
```

## DiscardPersistedState

Deletes the saved run of a machine.

**In:** machineName

**Out:** discarded

**Example.** The saved run belongs to an old definition, and the automation abandons it. When there is no saved run, the
method returns `true`, and `discarded` is `false`.

```csharp
machine.DiscardPersistedState("InvoiceWorker", out bool discarded, out string message);  // abandon it
```

**Limits**

- **The saved run is deleted** and cannot be resumed.
- Refused while this component or another owner has that machine enabled. Call `DisablePersistence` first.
- Links and special names are refused, as in [`EnablePersistence`](#enablepersistence). One link is not: when `state.json`
  itself is a link, this method removes the link and not its target.
- It removes only the saved state, while it holds the ownership lock. The folder and the lock file stay, on purpose: to delete
  them after the lock is released could collide with a new owner.

## Written before it is applied

With persistence enabled, every state change and every context change is **written before it is applied**. It is flushed to
the disk before the file is swapped in, so a power loss right after it cannot leave an empty or partial file.

If the write fails (disk full, permissions, antivirus lock), the call returns `false` with a message and **nothing
changes**: no transition, no context change, no events. You can correct the problem and try the same call again. The machine
can never be in a state that the disk does not know about.

Declined triggers are in the history but do not cause a write. So a `Fire` that is only declined cannot fail because of a
disk problem. They reach the disk with the next real change.

## What is refused, and why

"Same remedy" means: call `DiscardPersistedState` to start fresh.

| Situation | Result |
|---|---|
| Saved run was made with a **different definition** | `EnablePersistence` returns `false` naming `DiscardPersistedState`. It is never silently resumed into a machine it does not fit. |
| Saved file is larger than 64 MB, or holds more than 1,000 context keys, keys longer than 128 characters, values longer than 4,096 characters, or more than 10,000 history entries | `false` with a message, same remedy. A saved context is treated as untrusted input and held to the same limits as `SetContext`. |
| The saved **sequence counter** is negative or at `long.MaxValue` (the next entry would wrap it) | `false` with a message, same remedy. The component itself never writes a counter it would refuse: past the ceiling a change fails with "sequence counter is exhausted" and `Reset` (which clears the history and restarts the numbering) recovers. |
| A saved **history record** is invalid: unknown kind, missing or unparseable timestamp, a record missing what its kind needs, a state the definition does not declare, a **rejection reason** other than NoTransition / GuardFailed / Finished / NotStarted / ReentrancyLimit, fields a kind never carries (a reason on a transition, a destination on a rejection), a transition the definition does not declare, a rejection whose reason does not fit the state it was made in ('Finished' outside a final state, 'NoTransition'/'GuardFailed' inside one, 'NotStarted' naming a state), a start/reset that enters anything but the definition's initial state, a move out of a final state (even through a wildcard), moves that do not chain (each move must leave the state the previous one entered, and the last must end in the saved current state), sequence numbers that do not run consecutively, a last number that does not match the saved sequence counter, or an **empty history** where one cannot be (a started machine always has at least its start entry, and a counter above zero means entries existed) | `false` with a message naming the bad entry, same remedy. History is read back by `GetHistoryJson` and numbered onward from, so it is checked as strictly as the rest. |
| The saved file records a **different machine name** than the one requested (a `state.json` copied or renamed in from another machine's folder) | `false` naming both names, same remedy. The folder name is the machine's identity, so a run is never resumed under the wrong one, even when two machines share a definition. |
| Saved file has a **duplicated field** (top level, a history entry, or a context key: two `started` fields, say) | `false` with a message naming it, same remedy. A JSON reader would silently keep the last one, so which value is right cannot be told and the file is treated as corrupt. |
| Saved file is corrupt, incomplete (any of the nine top-level fields absent - including `started`, which would otherwise read as "not started" - or a missing or invalid `enteredUtc` - required of unstarted snapshots too), inconsistent (not started yet naming a current state), from a newer schema, or names an unknown state | `false` with a message, same remedy. It is never patched up: a missing timestamp is not replaced with "now", and a missing context or history is not treated as empty. |
| Another component or process already owns that `machineName` | `false` ("already open"). One owner per saved machine. |
| The **machine folder is a link** (a symbolic link or a junction) | `EnablePersistence` and `DiscardPersistedState` return `false` and do nothing. Files in another folder could be changed or deleted. To keep the run, see [A refused run](#a-refused-run). |
| The lock file `.machine.lock` is a link | `false` from both methods. The message has the path: delete the link and try again. |
| `state.json` is a link | `EnablePersistence` returns `false`. Replace the link with the real file, or call `DiscardPersistedState`: it removes the link and not its target. |
| The machine name **ends in a dot**, is a **Windows device name** (`CON`, `NUL`, `COM1`, `LPT1`, also with an extension), or has a control character or one of `" < > \| : * ?` | `false` from both methods, on every system. Windows reads such a name as something else, for example `foo.` as `foo`. |
| The machine name is **another name of an existing folder**, such as its short 8.3 name (`INVOIC~1`) | `false` from both methods. Use the full name. |
| The saved file has more than 300,000 names and values in all, or one text longer than 98,304 bytes | `false` with a message naming `DiscardPersistedState`. This component never writes such a file. It is refused before it can fill the memory. |
| The saved file is UTF-16 | `false`, same remedy. This component writes UTF-8. To keep the run, save the file as UTF-8. |
| A timestamp in the saved file is longer than 64 characters | `false`, same remedy. |
| The saved run was entered **more than 24 hours in the future** | `false`, same remedy. `GetSecondsInState` would stay 0. Look at the computer's clock first. When the difference is smaller, the run is restored and its time in the state counts from the restore. |
| A change would make the saved file **larger than 64 MB** | The change returns `false` and nothing changes, because the file could not be restored. Set a lower `MaximumHistoryEntries` and try again, remove context values, or call `Reset`. |
| A name, a context value or a guard value has **half of a character pair** (a lone surrogate) | `false` from the method that gets it. Such text cannot be saved. |
| The system has no `LocalApplicationData` folder for the account | `false` from both methods. |
| The lock file cannot be opened for another reason than another owner | `false` with the text of the system. |
| Enabling after `Start` | `false`: the saved run would be overwritten. |
| Changing the definition while enabled | `false`: the saved run belongs to the current definition. |

## A refused run

Earlier versions accepted linked folders and some names that are refused now.

- **The machine folder is a link:** delete the link, make a normal folder with the same
  name, and copy `state.json` from the other folder into it. The run then resumes.
- **A run that was saved under a name such as `foo.` or `CON`:** it cannot be resumed under
  that name. Start a new run with an ordinary name. On Windows the file of `foo.` is in the
  folder of `foo`, so `foo` is refused too ("belongs to machine 'foo.'"): call
  `DiscardPersistedState("foo", ...)` first.
- **A short 8.3 name:** the folder has the name that was used first. Use its full name.

## Cautions for a saved run

- History and event details never contain the actual values of the context. The context itself is in the file as plain text.
- Persistence keeps the machine's memory, not the world's. After a crash the outside world may have moved on: a queue item
  may have been leased, a form half filled. Decide what each state means on resume (the
  [queue-worker example](WorkingAQueue.md) maps a resumed `Processing` to a `recovered` trigger).
- Every change writes the whole state, with up to `MaximumHistoryEntries` history entries. Leave it at 100, unless you need
  a longer trail. What a lower number does to the saved file is in
  [its limits](Properties.md#maximumhistoryentries-setmaximumhistoryentries).
