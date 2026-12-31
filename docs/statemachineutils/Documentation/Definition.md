# Definition

[Find a method](../../../CrossReference.md#statemachineutils-definition) · [Exact signatures](../README.md#definition) · [All pages](README.md)

Declare the machine, as JSON or with method calls.

A machine is a set of **states** and **transitions**. Each transition says: *from this state, when this trigger is fired,
go to that state*, and optionally only if its guards pass (see [Context and guards](Context.md)).

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why, and the definition is not changed.
- Names of states and triggers are case-insensitive. Values come back in the casing that you declared.
- Six of these methods change the definition, and they are refused at some moments: see
  [Changing a definition](#changing-a-definition).

**On this page:** [The JSON format](#the-json-format) · [LoadDefinitionJson](#loaddefinitionjson) · [ValidateDefinitionJson](#validatedefinitionjson) · [GetDefinitionJson](#getdefinitionjson) · [AddState](#addstate) · [SetInitialState](#setinitialstate) · [AddTransition](#addtransition) · [AddTransitionSimple](#addtransitionsimple) · [ClearDefinition](#cleardefinition) · [Changing a definition](#changing-a-definition)

## The JSON format

```json
{
  "name": "Onboarding",
  "initial": "Draft",
  "states": [ "Draft", "Review", { "name": "Approved", "final": true } ],
  "transitions": [
    { "from": "Draft",  "trigger": "submit",  "to": "Review" },
    { "from": "Review", "trigger": "approve", "to": "Approved" },
    { "from": "Review", "trigger": "reject",  "to": "Draft" }
  ]
}
```

- A state is a plain string, or `{ "name": ..., "final": true }`. A **final** state ends the machine: no transitions
  leave it, and further triggers are declined with `Finished`.
- `"from": "*"` matches any non-final state. It is handy for `abort` or `timeout`.
- Transitions for the same state and trigger are tried **in the order written**, and the first whose guards all pass wins.
  That gives if/else without an OR operator: put the guarded transition first, and an unguarded one after it as the fallback.
- Names are case-insensitive. Two states that differ only by case are an error.
- Comments and trailing commas are accepted.

## LoadDefinitionJson

Checks and loads a JSON definition. It replaces the current one and stops the machine. The context is kept.

**In:** definitionJson

**Example.** The automation loads the machine from a text resource when it starts.

```csharp
if (!machine.LoadDefinitionJson(json, out string message))
    Log(message);            // says exactly what is wrong, and the previous definition is untouched
```

**Limits**

- **It stops a running machine.** The run and its history are gone, and only the context stays.
- **The definition is checked as a whole before anything changes.** With any error it is rejected whole, and the machine
  keeps the previous one. Errors are: no states, an `initial` that is missing, unknown or final, duplicate states,
  transitions to or from unknown states, transitions that leave a final state, unknown guard operators, a text where a guard
  needs a number, and the size limits.
- **A misspelled, unknown or repeated JSON property is an error**, and is not ignored. Examples are `"trigers"`, or two
  `"initial"` values.
- Transitions for one state and trigger are tried in the order written. An unguarded one hides all that come after it.
- At most 500 states, 5,000 transitions, 20 guards for each transition, 128 characters for each name, 1,024 characters for
  each guard value, and 2,000,000 characters (2 MB) of JSON. Text with half of a character pair (a lone surrogate) is refused.
- Refused inside an event handler. From another thread, it waits until the running handlers are done.
- Refused while persistence is enabled: see [Changing a definition](#changing-a-definition).

## ValidateDefinitionJson

Checks a JSON definition without loading it, and gives a report.

**In:** definitionJson

**Out:** reportJson, with `valid`, `errors`, `warnings`, `stateCount` and `transitionCount`

**Example.** A check at design time, or a test, shows likely mistakes before the robot runs.

```csharp
machine.ValidateDefinitionJson(json, out string report, out string message);
// {"valid":true,"errors":[],"warnings":["State 'Orphan' is unreachable ..."],"stateCount":4,"transitionCount":5}
```

The checks are those of [`LoadDefinitionJson`](#loaddefinitionjson). Warnings do not stop a load. They show likely
mistakes: a state that cannot be reached, a non-final state with no way out, and a transition that can never fire because
an earlier unguarded one always wins.

**Limits**

- **`true` does not mean that the definition is valid.** It means that the check ran. Read `valid` in the report. The
  result is `false` when `definitionJson` is empty.
- The report lists at most 100 errors and 100 warnings.
- Warnings are only in a report without errors. Correct the errors first, and check again.

## GetDefinitionJson

Gives the current definition as JSON, also when you built it with method calls.

**In:** nothing

**Out:** definitionJson

**Example.** The automation saves a machine that was built with `AddState` and `AddTransition`, to load it as JSON later.

```csharp
machine.GetDefinitionJson(out string definitionJson, out string message);
```

## AddState

Adds a state. Set `isFinal` to `true` for a state that ends the machine.

**In:** name [isFinal = false]

**Example.** For a small machine you can skip JSON. Add the states before the transitions that use them.

```csharp
machine.AddState("Draft", out string message);
machine.AddState("Review", out message);
machine.AddState("Approved", out message, isFinal: true);
machine.SetInitialState("Draft", out message);
machine.AddTransitionSimple("Draft", "submit", "Review", out message);   // no guard: from, trigger, to
machine.AddTransition("Review", "approve", "Approved", out message,
                      guardKey: "reviewer", guardOp: GuardOperator.Exists);
```

The whole definition is checked at [`Start`](Running.md#start).

**Limits**

- The name must be new. Two names that differ only by case are the same name. `*` cannot be the name of a state.
- At most 500 states, and 128 characters for each name.
- Refused while the machine runs, and while persistence is enabled: see [Changing a definition](#changing-a-definition).

## SetInitialState

Sets the state that the machine enters on `Start`. It is the `"initial"` of the JSON.

**In:** name

**Example.** A machine that is built with method calls needs an initial state before `Start`.

```csharp
machine.SetInitialState("Draft", out string message);
```

**Limits**

- The state must exist already, and it cannot be a final state.
- Refused while the machine runs, and while persistence is enabled: see [Changing a definition](#changing-a-definition).

## AddTransition

Adds a transition, with one guard if you want.

**In:** fromState, trigger, toState [guardKey = null] [guardOp = GuardOperator.None] [guardValue = null]

`guardOp` is a drop-down in Robot Studio: `Equal`, `NotEqual`, `In`, `NotIn`, `GreaterThan`, `LessThan`, `Exists`,
`NotExists`, or `None` for no guard. They mean the same as the JSON operators in
[Guard operators](Context.md#guard-operators). Use `*` as `fromState` for any non-final state.

**Example.** An amount below 10,000 is posted. Every other amount goes to a person.

```csharp
machine.AddTransition("Validated", "post", "Posted", out string message,
                      guardKey: "amount", guardOp: GuardOperator.LessThan, guardValue: "10000");
machine.AddTransitionSimple("Validated", "post", "ManualReview", out message);   // the fallback comes second
```

**Limits**

- **The order counts.** Transitions for one state and trigger are tried in the order in which you add them, and the first
  whose guard passes wins. Add the guarded one first. An unguarded one hides all that come after it.
- **A missing key fails every comparison.** Only `NotExists` passes. `Equal` compares text, so `"007"` does not equal
  `"7"`: use `GreaterThan` or `LessThan` for numbers.
- One guard at most. For several guards on one transition, use [`LoadDefinitionJson`](#loaddefinitionjson).
- A guard needs both `guardKey` and `guardOp`. It needs `guardValue` too, except for `Exists` and `NotExists`: these take no
  value.
- Both states must exist already, and `fromState` cannot be a final state.
- At most 5,000 transitions, 128 characters for each name, and 1,024 characters for `guardValue`.
- Refused while the machine runs, and while persistence is enabled: see [Changing a definition](#changing-a-definition).

## AddTransitionSimple

Adds a transition without a guard. It is `AddTransition` with only from, trigger and to.

**In:** fromState, trigger, toState

**Example.** A person can stop the process in every state that is not final.

```csharp
machine.AddTransitionSimple("*", "abort", "Failed", out string message);
```

**Limits**

- **The order counts.** This transition always passes, so it hides every transition for the same state and trigger that you
  add after it. Add it last.
- Both states must exist already, and `fromState` cannot be a final state.
- At most 5,000 transitions, and 128 characters for each name.
- Refused while the machine runs, and while persistence is enabled: see [Changing a definition](#changing-a-definition).

## ClearDefinition

Removes the whole definition and stops the machine. The context is kept.

**In:** nothing

**Example.** The automation builds another machine with the same component.

```csharp
machine.ClearDefinition(out string message);
machine.AddState("Waiting", out message);
```

**Limits**

- **It stops a running machine.** The run and its history are gone, and only the context stays.
- Refused inside an event handler. From another thread, it waits until the running handlers are done.
- Refused while persistence is enabled: see [Changing a definition](#changing-a-definition).

## Changing a definition

`LoadDefinitionJson` and `ClearDefinition` stop the machine (the context is kept). `AddState`, `SetInitialState`,
`AddTransitionSimple` and `AddTransition` are refused while it is running, and their `message` says so.

While [persistence](Persistence.md) is enabled the definition is frozen: **all six** methods above, including
`LoadDefinitionJson` and `ClearDefinition`, are refused, because the saved run belongs to the current definition. So for a
persisted machine the order is:

1. `DisablePersistence` (the saved file is kept).
2. `ClearDefinition` or `LoadDefinitionJson` to replace the definition (this also stops a running machine). Or, if the
   machine is not running, just add to it.
3. If the saved run no longer fits the new definition, `DiscardPersistedState` before you call `EnablePersistence` again.
   Otherwise the restore is refused.
