# Context and guards

[Find a method](../../../CrossReference.md#statemachineutils-context) · [Exact signatures](../README.md#context) · [All pages](README.md)

Store the facts that decide which transition the machine takes.

Guards cannot run your code, because Robot Studio cannot pass code into a component. So a guard is a **declarative test
against the context of the machine**: a set of text keys and values that you fill in from the automation.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- Keys are case-insensitive: `Amount` and `amount` are the same key. Spaces before and after a key are removed.
- A change of the context raises no event.

**On this page:** [SetContext](#setcontext) · [GetContext](#getcontext) · [RemoveContext](#removecontext) · [ClearContext](#clearcontext) · [GetContextJson](#getcontextjson) · [Guard operators](#guard-operators) · [Rules of thumb](#rules-of-thumb)

## SetContext

Sets a text value that guards can test. An existing value of the key is replaced.

**In:** key, value

**Example.** The automation stores the invoice amount **before** it fires the trigger whose guard reads it.

```csharp
machine.SetContext("amount", "2500", out string message);
machine.FireSimple("post", out message);
```

**Limits**

- **Store no secrets.** With persistence the context is written to disk as plain text. Never put a password, a token or
  personal data in it.
- With persistence, set the context **after** [`EnablePersistence`](Persistence.md#enablepersistence). A restore replaces
  the whole run, so `EnablePersistence` refuses a saved run when the context already has values.
- At most 1,000 keys. A key has at most 128 characters, and a value at most 4,096.
- A null value is refused: use `RemoveContext`. Text with half of a character pair (a lone surrogate) is refused too,
  because it cannot be saved.
- With persistence, the change is [written before it is applied](Persistence.md#written-before-it-is-applied). If the
  write fails, or if the saved file would be larger than 64 MB, the method returns `false` and the context does not change.

## GetContext

Reads a value.

**In:** key

**Out:** exists, value

**Example.** The automation reads the amount, and asks for it when nobody has set it. A missing key is a normal result:
the method returns `true`, and `exists` is `false`.

```csharp
machine.GetContext("amount", out bool exists, out string value, out string message);
if (!exists) Log("no amount yet");
```

## RemoveContext

Removes a key.

**In:** key

**Out:** removed

**Example.** The approval of the last item must not count for the next one. A missing key is a normal result: the method
returns `true`, and `removed` is `false`.

```csharp
machine.RemoveContext("approvedBy", out bool removed, out string message);
```

**Limits**

- With persistence, the change is [written before it is applied](Persistence.md#written-before-it-is-applied). If the
  write fails, the method returns `false` and the key stays.

## ClearContext

Removes every key.

**In:** nothing

**Example.** The automation starts on a new document and keeps the current state. To go back to the initial state too,
use [`Reset`](Running.md#reset) with `clearContext: true`.

```csharp
machine.ClearContext(out string message);
```

**Limits**

- With persistence, the change is [written before it is applied](Persistence.md#written-before-it-is-applied). If the
  write fails, the method returns `false` and every key stays.

## GetContextJson

Gives the whole context as a JSON object, with the keys sorted.

**In:** nothing

**Out:** json

**Example.** The automation logs all facts when a trigger is declined.

```csharp
machine.GetContextJson(out string json, out string message);      // {"amount":"2500"}
```

## Guard operators

```json
{ "from": "Validated", "trigger": "post", "to": "Posted",
  "guards": [ { "key": "amount", "op": "lessThan", "value": "10000" },
              { "key": "region", "op": "in",       "value": "EU, UK" } ] }
```

All guards on a transition must pass (AND). For OR, write two transitions: they are tried in order, and the first one
that passes wins.

| Operator | Passes when | Value |
|---|---|---|
| `equals` | the key exists and its text equals the value (case-insensitive) | required |
| `notEquals` | the key exists and its text differs (case-insensitive) | required |
| `in` | the key exists and equals one item of a comma-separated list (case-insensitive) | required, e.g. `"EU, UK"` |
| `notIn` | the key exists and equals none of them (case-insensitive) | required |
| `greaterThan` | the key exists and both sides are numbers and it is larger | required, numeric |
| `lessThan` | the key exists and both sides are numbers and it is smaller | required, numeric |
| `exists` | the key is present (even with an empty value) | none |
| `notExists` | the key is absent | none |

- **A missing key fails every comparison.** Only `notExists` passes, so a value that was never set can never satisfy a
  guard by accident. That includes `notEquals` and `notIn`: "the key is not X" is false when there is no key.
- **`equals` compares text.** `"007"` does not equal `"7"`, and `"10"` does not equal `"10.0"`. Use `greaterThan` or
  `lessThan` when you mean numbers.
- Numbers are read with the invariant culture (`10.5`, `1e3`). A value that is not a number fails a numeric guard, and
  gives no error.
- A guard `value` that is a JSON number or boolean is accepted and treated as its text.
- A value on `exists` or `notExists`, or an empty item in an `in` or `notIn` list (`"EU,,UK"`, a trailing comma), is
  rejected when the definition is loaded, and not silently ignored.

## Rules of thumb

- Keep the context to **facts that a guard needs** (an amount, a flag, a counter), not payloads. Everything is text, and
  it is written to disk when persistence is on.
- Set the context **before** the `Fire` whose guards read it.
