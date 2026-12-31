# Json

[Find a method](../../../CrossReference.md#valuestoreutils-json) · [Exact signatures](../README.md#json) · [All pages](README.md)

Write the whole store as JSON text, and fill a store from JSON or from the properties of a .NET object.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- **Both load methods are all or nothing.** When one fails, nothing that was in the store changes, also with `clearExisting: true`.

**On this page:** [TryGetJson](#trygetjson) · [TryLoadFromJson](#tryloadfromjson) · [TryLoadFromObject](#tryloadfromobject)

## TryGetJson

Gives the whole store as JSON text. This is also the way to get a copy of the values.

**In:** nothing

**Out:** json

**Example.** The automation passes all values to the next step as one text.

```csharp
store.TryGetJson(out string json, out string message);
```

**Limits**

- **The text has every value in plain text, also passwords.** Do not write it to a log or a file when the store has secrets.
- **It fails for a value that cannot be written as JSON.** Only an object that the automation stored itself, with `SetValue`,
  `SetPath`, `AddIfMissing` or `TryLoadFromObject`, can cause that. You get `false` with a message when the object:
  - is of a type that JSON cannot hold, such as a raw handle or a stream
  - has a NaN or Infinity in it
  - refers to itself
  - makes the store deeper than 64 levels. The store itself is level 1.
- It returns `false` for text longer than 256 MiB, for example when an object holds one object many times.
- **Dates and Guids become text, and numbers can get another type** when you load the text again. The [Get](Get.md) methods convert
  them back. A date in UTC then comes back in the local time of the computer.
- [`TryLoadFromJson`](#tryloadfromjson) can read the text only when it is not longer than
  [`MaximumInputCharacters`](Configuration.md#maximuminputcharacters).

## TryLoadFromJson

Loads the properties of a JSON object into the store. Nested objects and lists become nested structures.

**In:** json, clearExisting

**Out:** loadedCount

**Example.** A later step fills a new store with the text that `TryGetJson` gave.

```csharp
var reloaded = new ValueStoreUtils();
reloaded.TryLoadFromJson(json, clearExisting: true, out int loadedCount, out string message);
```

**Limits**

- **`clearExisting: true` removes all entries that were there**, but only when the load works. With `false`, a key that is there
  already gets the new value.
- The JSON must be an object. A list or a single value at the top gives `false` with a message.
- **It loads only the top level as keys, and does not merge deeper.** A nested object replaces the one that is there as a whole. For
  a merge of all levels, use `JsonUtils.TryMergeJson` first, and load the result.
- **It refuses JSON that is too long, too deep or has a number that is too large:**
  - text longer than [`MaximumInputCharacters`](Configuration.md#maximuminputcharacters). Text at the default limit can use
    several hundred MB of memory while it is read.
  - more than 64 nested levels
  - a number too large for a Double, such as `1e999`
- **A very long number can lose digits.** A number that a Double would change is stored as a Decimal and keeps its digits. A number
  that a Decimal cannot hold either (more than about 28 digits, or a very small one) is a Double and loses digits. Send it as text,
  in quotes, to keep it. Examples are at [`SetJson`](Set.md#setjson).
- **Of repeated names in the JSON, the last one wins**, and `loadedCount` counts entries, not names. Another system that reads the
  same JSON can see the first one.
- Names in nested levels always ignore case, also when `CaseSensitiveKeys` is `true`.

## TryLoadFromObject

Loads the public properties of a .NET object into the store, each one under its own name.

**In:** source, clearExisting

**Out:** loadedCount

**Example.** The automation takes the fields of an order object, and changes them one by one.

```csharp
store.TryLoadFromObject(myOrderObject, clearExisting: true, out int loadedCount, out string message);
```

**Limits**

- **It runs every public getter, and loads what it returns, also a `Password`.** [`TryGetJson`](#trygetjson) then writes that in
  plain text. Do not give it an object with secrets, or with getters that change something.
- **`clearExisting: true` removes all entries that were there**, but only when the load works. A null `source` works: it loads
  nothing, and the store is then empty.
- It loads one level. A nested object is stored as it is, not as keys of its own, and a [path](Path.md) cannot go into it. To reach
  its values, set them with [`SetPath`](Path.md#setpath).
- A `Dictionary` gives its own properties, such as `Count` and `Keys`, and not its entries.
- The values are not checked. A NaN or Infinity makes a later [`TryGetJson`](#trygetjson) fail, and so does a type that JSON cannot
  hold.
- When one getter throws, nothing is loaded.
