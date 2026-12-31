# Helpers

[Find a method](../../../CrossReference.md#valuestoreutils-helpers) · [Exact signatures](../README.md#helpers) · [All pages](README.md)

Do in one step what otherwise takes two or more: check for an empty value, set a default, take a value out, add JSON, and search
for keys.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- A missing key is a normal result, not a failure.
- Upper and lower case in a key follow [`CaseSensitiveKeys`](Configuration.md#casesensitivekeys).

**On this page:** [IsEmpty](#isempty) · [AddIfMissing](#addifmissing) · [RemoveAndGetValue](#removeandgetvalue) · [Merge](#merge) · [FindKeysJson](#findkeysjson)

## IsEmpty

Tells if a key is missing, is null, or has text with only spaces or nothing at all.

**In:** key

**Out:** isEmpty

**Example.** The automation fills in the middle name only when there is one.

```csharp
store.IsEmpty("MiddleName", out bool isEmpty, out string message);
if (!isEmpty) TypeIntoField(store.GetString("MiddleName"));
```

**Limits**

- `isEmpty` is also `true` when the method fails, for example for a blank key. Look at the result first.
- An empty JSON object or list is not empty here: `isEmpty` is `false`.

## AddIfMissing

Sets a value only when the key is not there yet.

**In:** key, value

**Out:** added

**Example.** The automation gives an order the normal priority, unless an earlier step set another one.

```csharp
store.AddIfMissing("Priority", "Normal", out bool added, out string message);
```

**Limits**

- A key whose value is null is there, so nothing is added.
- **It refuses NaN and Infinity**, also when the key is there already. A NaN or Infinity inside an object is not checked, and
  [`TryGetJson`](Json.md#trygetjson) then fails.
- It keeps an object as it is, and makes no copy, as [`SetValue`](Core.md#setvalue) does.

## RemoveAndGetValue

Removes a key, and gives its value in the same step.

**In:** key

**Out:** found, value

**Example.** A flag must work only one time. The automation reads it and removes it together.

```csharp
store.RemoveAndGetValue("TempFlag", out bool found, out object value, out string message);
```

**Limits**

- **The value is no longer in the store.** To only read it, use [`TryGetValue`](Core.md#trygetvalue).

## Merge

Adds the properties of a JSON object to the store. `overwrite` decides what happens to a key that is there already.

**In:** sourceJson, overwrite

**Out:** mergedCount

**Example.** The automation adds the answer of a web service, and keeps the values that it has.

```csharp
store.Merge("{\"Status\":\"Closed\",\"Priority\":1}", overwrite: false, out int mergedCount, out string message);
```

It is all or nothing: when it returns `false`, the store stays as it was.

**Limits**

- **It merges only the top level.** With `overwrite: true`, a nested object is replaced as a whole, and not merged key by key. For
  a merge of all levels, use `JsonUtils.TryMergeJson` first, and give the result to [`TryLoadFromJson`](Json.md#tryloadfromjson).
- **It refuses JSON that is too long, too deep or has a number that is too large**, also when the key of that number is not merged:
  - text longer than [`MaximumInputCharacters`](Configuration.md#maximuminputcharacters). Text at the default limit can use
    several hundred MB of memory while it is read.
  - more than 64 nested levels
  - a number too large for a Double, such as `1e999`
- **A very long number can lose digits.** A number that a Double would change is stored as a Decimal and keeps its digits. A number
  that a Decimal cannot hold either (more than about 28 digits, or a very small one) is a Double and loses digits. Send it as text,
  in quotes, to keep it. Examples are at [`SetJson`](Set.md#setjson).
- **Of repeated names in the JSON, the last one wins**, and `mergedCount` counts entries, not names. Another system that reads the
  same JSON can see the first one.
- Names in nested levels always ignore case, also when `CaseSensitiveKeys` is `true`.

## FindKeysJson

Gives the keys that match a pattern with `*`, as a JSON array.

**In:** wildcardPattern

**Out:** keysJson

**Example.** The automation finds all fields of the customer.

```csharp
store.FindKeysJson("Cust_*", out string keysJson, out string message);      // ["Cust_Name","Cust_Id"]
```

- `*` matches any characters, also none and line breaks. Every other character is itself, also `?` and `.`.
- Upper and lower case follow [`CaseSensitiveKeys`](Configuration.md#casesensitivekeys), in the same way on every computer.
- A pattern that is null or empty, or that matches nothing, gives `[]` and `true`.
- It searches only the keys at the top level.
