# Events

[Find an event](../../../CrossReference.md#statemachineutils-events) · [Exact types](../README.md#events) · [All pages](README.md)

React when the machine changes its state, finishes, or declines a trigger.

**For every event on this page**

- For a transition that worked, the order is always `StateExited`, `TransitionFired`, `StateEntered`, and then
  `MachineFinished` if the new state is final.
- The data is text and never null, so it wires to a data port. Empty text means "not applicable". The one exception is
  the number `ElapsedMs` of `StateExited`.
- A handler runs on the thread that called `Fire`, `Start` or `Reset`, and that call waits until every handler is done.
  See [Threads and order](#threads-and-order).
- **Read [What a handler must not do](#what-a-handler-must-not-do) before you write a handler.** The main points: do not
  wait in it for another thread that fires the same machine, and do not fire trigger after trigger from handlers.

**On this page:** [StateExited](#stateexited) · [TransitionFired](#transitionfired) · [StateEntered](#stateentered) · [MachineFinished](#machinefinished) · [TransitionRejected](#transitionrejected) · [Threads and order](#threads-and-order) · [What a handler must not do](#what-a-handler-must-not-do) · [When no event comes](#when-no-event-comes)

## StateExited

The machine leaves a state. Comes before `TransitionFired` and `StateEntered`.

**Data:** PreviousState, NewState, Trigger, ElapsedMs. `ElapsedMs` is how long the machine was in the state that it
leaves, in whole milliseconds.

**Example.** The automation logs how long each step took.

```csharp
machine.StateExited += (s, e) => Log($"left {e.PreviousState} after {e.ElapsedMs} ms");
```

**Limits**

- `ElapsedMs` runs from the recorded entry time of the state to the recorded entry time of the new one. With persistence,
  these are the times that are saved with the run. So the durations of the states add up exactly.
- `ElapsedMs` does not count the time of a persistence write or of your handlers. That time falls in the *new* state.
- For a run that was restored from [persistence](Persistence.md), `ElapsedMs` counts from the original entry time, so it
  includes the time that the robot was down.
- `ElapsedMs` is never negative. If the system clock is set back, the one duration over that moment is 0, and only that one
  breaks "adds up exactly". Later durations use the corrected clock, so they are not too long.
- A declined trigger raises no `StateExited`, so it reports no duration.

## TransitionFired

Once for each transition that worked.

**Data:** PreviousState, NewState, Trigger

**Example.** The automation keeps its own audit trail with one line for each step.

```csharp
machine.TransitionFired += (s, e) => Log($"{e.Trigger}: {e.PreviousState} -> {e.NewState}");
```

## StateEntered

The machine enters a state, also the first one on `Start` or `Reset`.

**Data:** PreviousState, NewState, Trigger. For the first state, PreviousState and Trigger are empty.

**Example.** The automation shows the current step to the user.

```csharp
machine.StateEntered += (s, e) => Log($"now in {e.NewState}");
```

## MachineFinished

Comes after `StateEntered`, when the new state is final.

**Data:** PreviousState, NewState, Trigger

**Example.** A message goes out when the run is complete.

```csharp
machine.MachineFinished += (s, e) => Notify($"finished in {e.NewState}");
```

## TransitionRejected

A trigger was declined.

**Data:** State, Trigger, Reason, Detail

- `Reason` is `NoTransition`, `GuardFailed`, `Finished` or `NotStarted`. [`Fire`](Running.md#fire) explains them.
- `Detail` is text for people. For `GuardFailed` it names the guard that failed.

**Example.** The automation logs why nothing happened.

```csharp
machine.TransitionRejected += (s, e) => Log($"{e.Trigger} declined in {e.State}: {e.Reason}. {e.Detail}");
```

**Limits**

- `ReentrancyLimit` raises no event, on purpose: a handler of this event that fires again would otherwise never end. It
  is in the `message` of `Fire` and in the history.
- `Detail` names a guard as it is in the definition: key, operator and expected value. It never has the actual value from
  the context.

## Threads and order

Unlike `FileWatchUtils` and `InterruptUtils`, which raise events on worker threads, this component starts no threads. Events are raised **synchronously
on the thread that called `Fire`, `Start` or `Reset`**, after the change is committed and outside the lock of the
component. That means:

- A handler sees the **new** state: `machine.CurrentState` already has it.
- A handler can safely call back into the machine, even from another thread.
- The call that raised the event does not return until every handler has run.
- **Concurrent callers take turns.** A transition and its events are one unit: while the handlers of one thread run,
  `Fire`, `Start` and `Reset` on another thread wait. So a handler is never told about one transition after another
  thread has already committed the next one, and events arrive in exactly the order of the transitions.
- Reads never wait for handlers: `CurrentState`, the history, `CanFire` and the context methods.

## What a handler must not do

- **Do not advance the machine in a loop through handlers.** A handler that fires the next trigger nests one level deeper
  each time, and at most 16 levels are allowed for each thread. Beyond that, `Fire` returns `true` with `ReentrancyLimit`
  in `message` (it is in the history, and it raises no event), and `Start` and `Reset` return `false`. Use a flat loop
  that reads `CurrentState` and calls `Fire`: see [Working a queue](WorkingAQueue.md). Short chains of a few transitions
  are fine.
- **Do not replace the definition or restore a run from a handler.** `LoadDefinitionJson`, `ClearDefinition` and
  `EnablePersistence` stop or replace the machine while the events of the last transition are still being delivered. So
  they return `false` with a message when a handler of this machine calls them. On another thread they wait until the
  handlers are done.
- **Do not let a handler wait for another thread that fires the same machine.** That thread waits for the handler, so
  both would wait forever. Let the handler start the work and return, and let the other thread fire on its own.
- **Do not rely on the exception of a handler.** A handler that throws is caught and logged with `Debug.WriteLine`, and
  then the exception is gone: no `message` carries it. The other handlers still run, and the change stands, because it was
  committed before the first event.

To dispose the component from a handler is safe. The transition that raised the event is already committed, and its other
handlers still run. Every later call says that the component is disposed. `Dispose` itself never waits for handlers.

## When no event comes

- `CanFire`, the query methods and changes of the context raise no events.
- Restoring a [saved run](Persistence.md) raises no events, because the machine does not move.
- A change that could not be saved raises no events, because it did not happen.
