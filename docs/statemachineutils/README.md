# StateMachineAutomation

A Pega Robot Studio-ready component (`StateMachineUtils`) that models a process
as **states, triggers, and guarded transitions**. Declare the machine once (as
JSON or with method calls), `Fire` triggers from the automation, and react to
`StateEntered` / `TransitionFired` events instead of scattering "where am I?"
variables and Switch components across the surface. Illegal transitions are
declined with a stable reason code instead of being silently accepted. Like
every component in this suite, its methods honor the never-throws contract:
invalid input and runtime failures return `False` with a descriptive message.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `StateMachineAutomation`
- Assembly: `StateMachineAutomation`
- One component instance is one machine (drop two components for two machines)

See the [step-by-step tutorial](Documentation/Tutorial.md) to build your first machine, and the [Documentation](Documentation/README.md) folder for worked examples.

## A machine in one screen

```json
{
  "name": "InvoiceFlow",
  "initial": "Received",
  "states": [
    { "name": "Received" }, { "name": "Validated" },
    { "name": "Posted", "final": true }, { "name": "Failed", "final": true }
  ],
  "transitions": [
    { "from": "Received",  "trigger": "validate", "to": "Validated" },
    { "from": "Validated", "trigger": "post",     "to": "Posted",
      "guards": [ { "key": "amount", "op": "lessThan", "value": "10000" } ] },
    { "from": "Validated", "trigger": "post",     "to": "Failed" },
    { "from": "*",         "trigger": "abort",    "to": "Failed" }
  ]
}
```

```csharp
machine.LoadDefinitionJson(json, out string message);
machine.SetContext("amount", "2500", out message);
machine.Start(out string state, out message);                 // Received
machine.Fire("validate", out state, out message);
machine.Fire("post", out state, out message);  // Posted
```

## Types

### `StateMachineTransitionEventArgs`

Payload of `TransitionFired`, `StateEntered` and `MachineFinished`.
All properties are non-null strings (an empty string means "not applicable"):
`PreviousState`, `NewState`, `Trigger`.

### `StateMachineExitEventArgs`

Payload of `StateExited`: the same `PreviousState`, `NewState` and `Trigger`, plus
`ElapsedMs` (a number): whole milliseconds the machine spent in the state
it is leaving, from when it entered that state to the entry time recorded for the
new one (so successive durations add up exactly, and neither a persistence write nor
your handlers are counted). It is never negative, and for a run restored from [persistence](Documentation/Persistence.md) it counts from
the original entry time, so it includes the time the robot was down.

### `StateMachineRejectedEventArgs`

Payload of `TransitionRejected`: `State`, `Trigger`, `Reason`
(`NoTransition`, `GuardFailed`, `Finished`, `NotStarted`) and `Detail`
(human-readable; names the failing guard as declared in the definition - key,
operator and expected value - but **never** the context's actual value).

## Constructors

| Constructor | Description |
|---|---|
| `StateMachineUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `StateMachineUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Properties

Examples and limits: [Properties](Documentation/Properties.md)

| Property | Type | Description |
|---|---|---|
| `CurrentState` | `string` | Read-only. The current state, or an empty string if the machine has not been started. |
| `IsFinished` | `bool` | Read-only. True once the machine has been started and has reached a final state. |
| `MachineName` | `string` | Read-only. The `name` from the loaded definition, or an empty string. |
| `MaximumHistoryEntries` | `int` | History entries kept (1-10,000, default 100); oldest are dropped first. **Can throw:** setting a number outside the range stops the automation. Use `SetMaximumHistoryEntries`: it returns `false` instead. |

## Events

Examples and limits: [Events](Documentation/Events.md)

| Event | Type | Description |
|---|---|---|
| `StateExited` | `EventHandler<StateMachineExitEventArgs>` | Raised when the machine leaves a state, before `TransitionFired` and `StateEntered`. Also carries `ElapsedMs`. |
| `TransitionFired` | `EventHandler<StateMachineTransitionEventArgs>` | Raised once per successful transition. |
| `StateEntered` | `EventHandler<StateMachineTransitionEventArgs>` | Raised when the machine enters a state - including the initial state on `Start`/`Reset`. |
| `MachineFinished` | `EventHandler<StateMachineTransitionEventArgs>` | Raised after `StateEntered` when the new state is final. |
| `TransitionRejected` | `EventHandler<StateMachineRejectedEventArgs>` | Raised when a trigger is declined (`NoTransition`, `GuardFailed`, `Finished`, `NotStarted`). |

## Methods

### Definition

Examples and limits: [Definition](Documentation/Definition.md)

| Method | Signature | Description |
|---|---|---|
| `LoadDefinitionJson` | `bool LoadDefinitionJson(string definitionJson, out string message)` | Validates and loads a JSON definition, replacing the current one and stopping the machine (context is kept). An invalid definition is rejected whole. |
| `ValidateDefinitionJson` | `bool ValidateDefinitionJson(string definitionJson, out string reportJson, out string message)` | Validates without loading. Returns `True` with `{valid, errors, warnings, stateCount, transitionCount}`; an invalid definition is reported inside the JSON. |
| `GetDefinitionJson` | `bool GetDefinitionJson(out string definitionJson, out string message)` | Returns the current definition as JSON. |
| `AddState` | `bool AddState(string name, out string message, bool isFinal = false)` | Adds a state. |
| `SetInitialState` | `bool SetInitialState(string name, out string message)` | Sets the state entered on `Start`. |
| `AddTransition` | `bool AddTransition(string fromState, string trigger, string toState, out string message, string guardKey = null, GuardOperator guardOp = GuardOperator.None, string guardValue = null)` | Adds a transition, optionally with one guard. `guardOp` is a drop-down (`GuardOperator`: `None`, `Equal`, `NotEqual`, `In`, `NotIn`, `GreaterThan`, `LessThan`, `Exists`, `NotExists`); leave it at `None` for no guard. Use JSON for several guards on one transition. |
| `AddTransitionSimple` | `bool AddTransitionSimple(string fromState, string trigger, string toState, out string message)` | The minimal `AddTransition`: an unconditional transition, nothing else. Use `AddTransition` when it needs a guard. |
| `ClearDefinition` | `bool ClearDefinition(out string message)` | Removes the whole definition and stops the machine. |

### Run

Examples and limits: [Running a machine](Documentation/Running.md)

| Method | Signature | Description |
|---|---|---|
| `Start` | `bool Start(out string currentState, out string message)` | Validates the definition and enters the initial state, raising `StateEntered`. Refused if already started. |
| `Reset` | `bool Reset(bool clearContext, out string currentState, out string message)` | Returns to the initial state (also starts an unstarted machine), clears history, raises `StateEntered`. |
| `Fire` | `bool Fire(string trigger, out string newState, out string message)` | Fires a trigger. `True` means the call worked: an empty `message` means it fired; text is the reason it was declined (`NoTransition`, `GuardFailed`, `Finished`, `NotStarted`, `ReentrancyLimit`). `False` means an error and `message` says what. |
| `FireSimple` | `bool FireSimple(string trigger, out string message)` | The minimal `Fire`, same result and message rules, without `newState`. |
| `CanFire` | `bool CanFire(string trigger, out bool canFire, out string rejectionReason, out string message)` | Reports whether a trigger would fire right now, without firing or raising events. |

### Query

Examples and limits: [Running a machine](Documentation/Running.md#getcurrentstate), and for `SetMaximumHistoryEntries` [Properties](Documentation/Properties.md#maximumhistoryentries-setmaximumhistoryentries)

| Method | Signature | Description |
|---|---|---|
| `GetCurrentState` | `bool GetCurrentState(out string currentState, out string message)` | The current state (empty before `Start`). |
| `IsStarted` | `bool IsStarted(out bool isStarted, out string message)` | Whether `Start`/`Reset` has been called. |
| `IsInFinalState` | `bool IsInFinalState(out bool isFinal, out string message)` | Whether the machine has reached a final state. |
| `GetAvailableTriggersDelimited` | `bool GetAvailableTriggersDelimited(out string triggers, out string message, string delimiter = ",")` | Triggers that would fire right now (guards evaluated), joined by a delimiter. Requires a started machine. |
| `GetAvailableTriggersJson` | `bool GetAvailableTriggersJson(out string json, out string message)` | The same, as a JSON array. |
| `GetSecondsInState` | `bool GetSecondsInState(out double seconds, out string message)` | Seconds since the current state was entered - poll it to detect a stuck step. |
| `GetHistoryJson` | `bool GetHistoryJson(out string json, out string message, int maxEntries = 100)` | The most recent history entries, oldest first: `{seq, utc, kind, trigger, from, to, reason, detail}`. |
| `SetMaximumHistoryEntries` | `bool SetMaximumHistoryEntries(int maximumEntries, out string message)` | Never-throws form of the `MaximumHistoryEntries` property. |

### Context

Examples and limits: [Context and guards](Documentation/Context.md)

| Method | Signature | Description |
|---|---|---|
| `SetContext` | `bool SetContext(string key, string value, out string message)` | Sets a text value that guards can test. Keys are case-insensitive. |
| `GetContext` | `bool GetContext(string key, out bool exists, out string value, out string message)` | Reads a value; a missing key is `True` with `exists == False`. |
| `RemoveContext` | `bool RemoveContext(string key, out bool removed, out string message)` | Removes a key; a missing key is `True` with `removed == False`. |
| `ClearContext` | `bool ClearContext(out string message)` | Removes every key. |
| `GetContextJson` | `bool GetContextJson(out string json, out string message)` | The whole context as a JSON object, keys sorted. |

### Persistence

Examples and limits: [Persistence](Documentation/Persistence.md)

| Method | Signature | Description |
|---|---|---|
| `EnablePersistence` | `bool EnablePersistence(string machineName, out string statePath, out bool restored, out string message)` | Makes state, context and history durable under `%LOCALAPPDATA%\AwesomeRpaUtils\StateMachines\<machineName>`. Call after loading the definition and **before** `Start`; restores a matching saved run. The context is saved in plain text: put no passwords or other secrets in it. |
| `DisablePersistence` | `bool DisablePersistence(out string message)` | Stops persisting and releases ownership; the saved file is kept. |
| `DiscardPersistedState` | `bool DiscardPersistedState(string machineName, out bool discarded, out string message)` | Deletes a machine's saved state. A missing one is `True` with `discarded == False`. |

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **A declined trigger is a normal outcome, not a failure.** `Fire` returns
  `True` (the call worked) and `message` tells you which it was: **empty means the
  trigger fired**; text is the reason it was declined - `NoTransition`,
  `GuardFailed`, `Finished`, `NotStarted` or `ReentrancyLimit` - and the machine
  stays where it was. `False` means an error (empty trigger, no definition
  loaded, a persistence write failure): `message` says what, and the machine is
  unchanged. The details of a decline (which guard failed) are in the
  `TransitionRejected` event and `GetHistoryJson`. `FireSimple` is the same
  without the `newState` output.
- **Names are case-insensitive** (states, triggers, context keys) and
  definitions with two names differing only by case are rejected. Events and
  return values use the casing declared in the definition.
- **Events fire synchronously on the thread that called `Fire`/`Start`/`Reset`**
  - unlike `FileWatchUtils`/`InterruptUtils`, which raise events on worker
  threads. A handler sees the new state and may call back in, nested at most 16
  deep per thread. Before you write one, read
  [What a handler must not do](Documentation/Events.md#what-a-handler-must-not-do).
- **Concurrent callers are serialized, so events always arrive in transition
  order.** A transition and the delivery of its events are one unit: while one
  thread's handlers run, another thread's `Fire`/`Start`/`Reset` waits its turn
  (a second thread can never commit a later transition between the first one's
  commit and its handlers). Reads - `CurrentState`, `GetHistoryJson`, `CanFire`,
  the context methods - are never blocked by a running handler. The flip side: a
  handler must not wait for another thread that fires *this same machine*, since
  that thread is waiting for the handler.
- **Do not store secrets in the context.** Context values are written to disk
  in plain text when persistence is enabled. History and event details name a
  failing guard as declared in the definition (key, operator, expected value)
  but never include the context's actual values.
- **Disposing never waits for handlers.** `Dispose` does not block behind a running event
  handler (a handler may be marshalling to the very thread that is disposing the
  component). A call that was already queued behind that handler when disposal
  happened is refused with a "disposed" message instead of running against a disposed
  component; one that had already committed finishes normally.
- **No timers, by design.** The component starts no threads. To detect a stuck
  step, poll `GetSecondsInState`. Deferred: timed auto-transitions, on-enter/
  on-exit actions, and hierarchical or parallel states.
- **Limits:** 500 states, 5,000 transitions, 20 guards per transition, 128
  characters per name, 1,000 context keys of up to 4,096 characters, a 2 MB
  definition, 10,000 history entries. A definition report lists at most 100 errors and 100
  warnings. Text with half of a character pair (a lone surrogate) is refused, because it
  cannot be saved.
- **Never throws.** The one exception in the surface is deliberate and
  design-time only: assigning an out-of-range value to the
  `MaximumHistoryEntries` *property* throws `ArgumentOutOfRangeException`, as
  `StackUtils.MaximumItems` does; `SetMaximumHistoryEntries` is the
  never-throws form.
- **Members with their own limits.** Read them before you use the member:
  - Properties: [`CurrentState`](Documentation/Properties.md#currentstate-isfinished-machinename), [`IsFinished`](Documentation/Properties.md#currentstate-isfinished-machinename), [`MachineName`](Documentation/Properties.md#currentstate-isfinished-machinename), [`MaximumHistoryEntries`](Documentation/Properties.md#maximumhistoryentries-setmaximumhistoryentries)
  - Events: [`StateExited`](Documentation/Events.md#stateexited), [`TransitionRejected`](Documentation/Events.md#transitionrejected)
  - Definition: [`LoadDefinitionJson`](Documentation/Definition.md#loaddefinitionjson), [`ValidateDefinitionJson`](Documentation/Definition.md#validatedefinitionjson), [`AddState`](Documentation/Definition.md#addstate), [`SetInitialState`](Documentation/Definition.md#setinitialstate), [`AddTransition`](Documentation/Definition.md#addtransition), [`AddTransitionSimple`](Documentation/Definition.md#addtransitionsimple), [`ClearDefinition`](Documentation/Definition.md#cleardefinition)
  - Run: [`Start`](Documentation/Running.md#start), [`Reset`](Documentation/Running.md#reset), [`Fire`](Documentation/Running.md#fire), [`FireSimple`](Documentation/Running.md#firesimple)
  - Query: [`GetAvailableTriggersDelimited`](Documentation/Running.md#getavailabletriggersdelimited-getavailabletriggersjson), [`GetAvailableTriggersJson`](Documentation/Running.md#getavailabletriggersdelimited-getavailabletriggersjson), [`GetSecondsInState`](Documentation/Running.md#getsecondsinstate), [`GetHistoryJson`](Documentation/Running.md#gethistoryjson), [`SetMaximumHistoryEntries`](Documentation/Properties.md#maximumhistoryentries-setmaximumhistoryentries)
  - Context: [`SetContext`](Documentation/Context.md#setcontext), [`RemoveContext`](Documentation/Context.md#removecontext), [`ClearContext`](Documentation/Context.md#clearcontext)
  - Persistence: [`EnablePersistence`](Documentation/Persistence.md#enablepersistence), [`DiscardPersistedState`](Documentation/Persistence.md#discardpersistedstate)
