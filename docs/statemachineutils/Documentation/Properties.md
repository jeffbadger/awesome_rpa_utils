# Properties

[Find a method](../../../CrossReference.md#statemachineutils) · [Exact types](../README.md#properties) · [All pages](README.md)

Read where the machine is, and set how much history it keeps.

**On this page:** [CurrentState, IsFinished, MachineName](#currentstate-isfinished-machinename) · [MaximumHistoryEntries, SetMaximumHistoryEntries](#maximumhistoryentries-setmaximumhistoryentries)

## CurrentState, IsFinished, MachineName

- `CurrentState`: The current state. Empty before the machine is started.
- `IsFinished`: `true` when the machine was started and has reached a final state.
- `MachineName`: The `name` from the loaded definition, or empty.

All three are read-only. They give the same information as the [query methods](Running.md#getcurrentstate), in a form
that you can wire to a Robot Studio data port.

**Example.** After a restart, the automation logs where the saved run stopped.

```csharp
Log(machine.MachineName + " is in " + machine.CurrentState);
if (machine.IsFinished) Log("This run is complete.");
```

**Limits**

- After `Dispose` they give empty text or `false`, and no error. An empty `CurrentState` can thus also mean that the
  component is disposed. The method [`GetCurrentState`](Running.md#getcurrentstate) tells the difference: it returns
  `false` with a message.

## MaximumHistoryEntries, SetMaximumHistoryEntries

- `MaximumHistoryEntries`: How many history entries are kept: 1 to 10,000, and 100 when you do not set it. The oldest
  entries go first.
- `SetMaximumHistoryEntries`: Sets the same number, and returns `false` with a message when it is not valid.

**In:** maximumEntries (only `SetMaximumHistoryEntries`)

**Example.** A long-running worker keeps a longer trail. The number comes from a settings file, so it can be wrong.

```csharp
if (!machine.SetMaximumHistoryEntries(entriesFromSettings, out string message))
    Log(message);                       // "maximumEntries must be between 1 and 10,000."
int kept = machine.MaximumHistoryEntries;
```

**Limits**

- `MaximumHistoryEntries`: **Setting it can throw.** A number outside 1 to 10,000 throws `ArgumentOutOfRangeException`,
  and that stops the automation. It is the only member of the component that throws, and it is meant for a fixed number
  that you set at design time. In an automation, use `SetMaximumHistoryEntries`.
- A lower number hides the older entries immediately. It does not rewrite the [saved file](Persistence.md) by itself:
  the next change that is saved, a transition or a context change, removes them there.
- With persistence, every change writes the whole history again. Leave it at 100, unless you need a longer trail. A
  lower number also helps when the saved file would become larger than 64 MB.
