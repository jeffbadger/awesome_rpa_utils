# Running a machine

[Find a method](../../../CrossReference.md#statemachineutils-run) · [Exact signatures](../README.md#run) · [All pages](README.md)

Start the machine, fire triggers, and ask where it is.

> [!WARNING]
> **`true` from `Fire` and `FireSimple` does not always mean that the trigger fired.** With `true`, look at `message`: empty means that it fired, and text is the reason why it was declined.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, there was an error and `message` says what.
- Names of triggers are case-insensitive.
- `Start`, `Reset`, `Fire` and `FireSimple` run your event handlers before they return. The other methods raise no events
  and change nothing, and they never wait for a running handler.

**On this page:** [Start](#start) · [Reset](#reset) · [Fire](#fire) · [FireSimple](#firesimple) · [CanFire](#canfire) · [GetCurrentState](#getcurrentstate) · [IsStarted](#isstarted) · [IsInFinalState](#isinfinalstate) · [GetAvailableTriggersDelimited, GetAvailableTriggersJson](#getavailabletriggersdelimited-getavailabletriggersjson) · [GetSecondsInState](#getsecondsinstate) · [GetHistoryJson](#gethistoryjson)

`SetMaximumHistoryEntries` is on the page [Properties](Properties.md#maximumhistoryentries-setmaximumhistoryentries).

## Start

Checks the definition and enters the initial state. Raises `StateEntered`. Context that you set before is kept.

**In:** nothing

**Out:** currentState

**Example.** The automation starts the machine and fires the first trigger.

```csharp
machine.Start(out string state, out string message);                    // enters the initial state
machine.Fire("submit", out state, out message);
```

**Limits**

- Refused when the machine is already started, also when it has finished. Use [`Reset`](#reset) to begin again.
- With persistence, first call `EnablePersistence`, and call `Start` only when [`IsStarted`](#isstarted) says `false`: a
  restored run can be started already.
- With persistence, the start is [written before it is applied](Persistence.md#written-before-it-is-applied). If the write
  fails, the method returns `false`, and the machine is not started.
- While the event handlers of another thread run, this call waits. Handlers can nest at most 16 calls of `Fire`, `Start`
  and `Reset` on one thread: beyond that, it returns `false`. See
  [What a handler must not do](Events.md#what-a-handler-must-not-do).

## Reset

Goes back to the initial state, clears the history, and raises `StateEntered`. It also starts a machine that was never
started, and it restarts one that has finished.

**In:** clearContext

**Out:** currentState

**Example.** The next document must not see the facts of the last one.

```csharp
machine.Reset(clearContext: true, out string state, out string message);
```

**Limits**

- **The history is deleted**, and with `clearContext: true` every context value too. Save what you need first, for example
  with [`GetHistoryJson`](#gethistoryjson).
- With persistence, the reset is [written before it is applied](Persistence.md#written-before-it-is-applied). If the write
  fails, the method returns `false` and nothing changes.
- While the event handlers of another thread run, this call waits. Handlers can nest at most 16 calls of `Fire`, `Start`
  and `Reset` on one thread: beyond that, it returns `false`. See
  [What a handler must not do](Events.md#what-a-handler-must-not-do).

## Fire

Fires a trigger.

**In:** trigger

**Out:** newState, the state that the machine is in after the call. With `true` you can branch on it, also when the trigger
was declined.

**Example.** The automation posts an invoice, and handles all three results.

```csharp
if (!machine.Fire("post", out string state, out string message))
    Log("error: " + message);
else if (!string.IsNullOrEmpty(message))
    Log("declined: " + message + ", still in " + state);
else
    Log("now in " + state);
```

| Result | `message` | Meaning |
|---|---|---|
| `true` | *(empty)* | The transition happened. `newState` is the state that you are now in. |
| `true` | `NoTransition` | The current state has no transition for that trigger. |
| `true` | `GuardFailed` | It has some, but every one had a guard that failed. |
| `true` | `Finished` | The machine is in a final state. |
| `true` | `NotStarted` | `Start` has not been called. |
| `true` | `ReentrancyLimit` | Handlers nested their calls more than 16 deep (see [Events](Events.md#what-a-handler-must-not-do)). |
| `false` | *error text* | Bad input (an empty trigger, no definition loaded), or a failed write of the saved run. The machine is not changed. |

**Limits**

- **`true` with text in `message` means that the trigger was declined**, and the machine stays where it was. That is a
  normal result, not an error.
- `message` does not say which guard failed: it is a short code that you can switch on. The details are in the event
  [`TransitionRejected`](Events.md#transitionrejected) and in [`GetHistoryJson`](#gethistoryjson).
- With persistence, a transition is [written before it is applied](Persistence.md#written-before-it-is-applied). If the write
  fails, or if the saved file would be larger than 64 MB, the result is `false`: no transition, and no events. A declined
  trigger writes nothing, so it cannot fail on a full disk.
- Your event handlers run on this thread, before the call returns. While the handlers of another thread run, this call waits.
  So a handler must not wait for another thread that fires this machine.
- A handler can fire again, but at most 16 levels deep on one thread. Beyond that, `message` is `ReentrancyLimit`.
- When a trigger has several transitions from the current state, the first one in the order of the definition whose guards
  all pass wins.

## FireSimple

The same as `Fire`, without `newState`.

**In:** trigger

**Example.** The automation does not need the state, only if the approval worked.

```csharp
machine.FireSimple("approve", out string message);   // true + empty message: fired
                                                     // true + "GuardFailed": declined
                                                     // false + text: an error
```

**Limits**

- **`true` with text in `message` means that the trigger was declined**, and the machine stays where it was.
- The other limits of [`Fire`](#fire) are the same here: a transition is written before it is applied, your handlers run
  before the call returns, the call waits for the handlers of another thread, and handlers can nest at most 16 levels.

## CanFire

Tells if a trigger would fire right now. It fires nothing and raises no events.

**In:** trigger

**Out:** canFire, rejectionReason

**Example.** The automation shows the "Approve" step only when the guards allow it.

```csharp
machine.CanFire("approve", out bool can, out string reason, out string message);
if (!can) Log("not possible now: " + reason);        // such as GuardFailed
```

## GetCurrentState

Gives the current state. Empty before `Start`.

**In:** nothing

**Out:** currentState

**Example.** A flat loop reads the state and does the work of that state.

```csharp
machine.GetCurrentState(out string state, out string message);
```

## IsStarted

Tells if `Start` or `Reset` has been called, or a started run was restored.

**In:** nothing

**Out:** isStarted

**Example.** After `EnablePersistence`, the automation starts only a new run.

```csharp
machine.IsStarted(out bool started, out string message);
if (!started) machine.Start(out string state, out message);
```

## IsInFinalState

Tells if the machine has reached a final state.

**In:** nothing

**Out:** isFinal

**Example.** The loop ends when the process is complete.

```csharp
machine.IsInFinalState(out bool isFinal, out string message);
```

## GetAvailableTriggersDelimited, GetAvailableTriggersJson

- `GetAvailableTriggersDelimited`: Gives the triggers that would fire right now, as one text with a delimiter between them.
- `GetAvailableTriggersJson`: Gives the same triggers as a JSON array.

**In:** [delimiter = ","] (only `GetAvailableTriggersDelimited`)

**Out:** triggers, or json

**Example.** The automation shows the user what is possible now. The guards are tested with the current context, so a
trigger whose guard would fail is not in the list.

```csharp
machine.GetAvailableTriggersDelimited(out string triggers, out string message);   // "approve,reject"
machine.GetAvailableTriggersDelimited(out triggers, out message, delimiter: "|"); // "approve|reject"
machine.GetAvailableTriggersJson(out string json, out message);                   // ["approve","reject"]
```

**Limits**

- They return `false` before `Start`. In a final state they return `true` and an empty list.

## GetSecondsInState

Gives the seconds since the machine entered the current state.

**In:** nothing

**Out:** seconds

**Example.** The automation checks from time to time if a step is stuck.

```csharp
machine.GetSecondsInState(out double seconds, out string message);
if (seconds > 600) Log("stuck for more than ten minutes");
```

**Limits**

- **The component has no timers.** Nothing happens by itself when a step takes too long: you must call this method again
  and again.
- It returns `false` before `Start`.
- For a run that was restored, it counts from the original entry time, so it includes the time that the robot was down. If
  the saved time is in the future, by at most 24 hours, it counts from the restore.

## GetHistoryJson

Gives the most recent history entries as a JSON array, the oldest first.

**In:** [maxEntries = 100]

**Out:** json

**Example.** Declined triggers are in the history too, so it answers "why did nothing happen?" afterwards.

```csharp
machine.GetHistoryJson(out string history, out string message, maxEntries: 20);
```

Each entry has `seq`, `utc`, `kind` (`start`, `reset`, `transition` or `rejected`), `trigger`, `from`, `to`, `reason` and
`detail`. Fields that do not apply are left out. `seq` numbers the entries one after another.

**Limits**

- `maxEntries` must be 1 to 10,000. Otherwise the result is `false`.
- You never get more than [`MaximumHistoryEntries`](Properties.md#maximumhistoryentries-setmaximumhistoryentries) entries,
  and that is 100 when you do not set it. The oldest entries go first.
- `Start`, `Reset` and a new definition clear the history, and `seq` begins again at 1.
- `detail` names a guard that failed as it is in the definition: key, operator and expected value. It never has the actual
  value from the context.
