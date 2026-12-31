# Core

[Find a method](../../../CrossReference.md#valuestoreutils-core) · [Exact signatures](../README.md#core) · [All pages](README.md)

Store, read and remove values as they are, without conversion. Everything else in the component builds on this.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- **A missing key is a normal result, not a failure.** `TryGetValue`, `ContainsKey` and `Remove` return `true`, `message` is
  null, and `found`, `exists` or `removed` is `false`.
- A null or blank key is refused.
- Upper and lower case in a key follow [`CaseSensitiveKeys`](Configuration.md#casesensitivekeys).

**On this page:** [SetValue](#setvalue) · [TryGetValue](#trygetvalue) · [ContainsKey](#containskey) · [Remove](#remove) · [Clear](#clear) · [GetCount](#getcount) · [GetKeys, GetKeysJson](#getkeys-getkeysjson)

## SetValue

Sets a value of any type for a key. It makes the key, or replaces the value that is there.

**In:** key, value

**Out:** nothing besides the result and `message`

**Example.** The automation keeps an order object for a later step.

```csharp
store.SetValue("Order", myOrderObject, out string message);
```

**Limits**

- **It refuses NaN and Infinity**, because JSON cannot write them. A NaN or Infinity inside an object is not checked, and
  [`TryGetJson`](Json.md#trygetjson) then fails.
- **It keeps an object as it is, and makes no copy.** A later change to that object changes the store too, outside its lock.
- It takes an object of any type and size. [`TryGetJson`](Json.md#trygetjson) fails for a type that cannot be written as JSON.

## TryGetValue

Reads the value of a key as it is, without conversion.

**In:** key

**Out:** found, value

**Example.** A later step takes the order object back.

```csharp
store.TryGetValue("Order", out bool found, out object order, out string message);
if (!found) Log("no order yet");
```

**Limits**

- **It returns the stored object itself, not a copy.** A change to a nested object changes the store, outside its lock, and can
  make an object that refers to itself. Use [`TryGetJson`](Json.md#trygetjson) for a copy.
- `found` tells if the key is there. It is also `true` for a key whose value is null.

## ContainsKey

Tells if a key is there, also when its value is null.

**In:** key

**Out:** exists

**Example.** The automation reads the customer screen only when an earlier step did not do that.

```csharp
store.ContainsKey("CustomerName", out bool exists, out string message);
if (!exists) ReadCustomerScreen();
```

## Remove

Removes a key and its value.

**In:** key

**Out:** removed

**Example.** The order of the last work item must not be used for the next one.

```csharp
store.Remove("Order", out bool removed, out string message);
```

To keep the key and remove only its value, use [`SetNull`](Set.md#setnull). To read the value at the same time, use
[`RemoveAndGetValue`](Helpers.md#removeandgetvalue).

## Clear

Removes every entry, and tells how many there were.

**In:** nothing

**Out:** removedCount

**Example.** The automation starts each work item with an empty store.

```csharp
store.Clear(out int removedCount, out string message);
```

**Limits**

- **It removes everything, and you cannot undo it.** Call [`TryGetJson`](Json.md#trygetjson) first when you still need the
  values.

## GetCount

Gives the number of entries. A nested structure counts as one entry.

**In:** nothing

**Out:** count

**Example.** The automation logs how many fields it read from a screen.

```csharp
store.GetCount(out int count, out string message);
Log(count + " fields");
```

## GetKeys, GetKeysJson

Both give every key at the top level: `GetKeys` as a list of texts, `GetKeysJson` as a JSON array.

Use `GetKeys` when the automation can go through a list. Use `GetKeysJson` when the next step expects JSON text, such as a log
or another JSON component.

**In:** nothing

**Out:** keys (`GetKeys`) or keysJson (`GetKeysJson`)

**Example.** The automation goes through all keys, and writes them to the log.

```csharp
store.GetKeys(out string[] keys, out string message);
foreach (string key in keys) { /* ... */ }

store.GetKeysJson(out string keysJson, out message);      // ["CustomerName","OrderId"]
```

An empty store gives an empty list, or `[]`.

**Limits**

- **Do not rely on the order of the keys.** After a key was removed, a new key can take its place in the list.
