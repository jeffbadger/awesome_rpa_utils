# Configuration

[Find a property](../../../CrossReference.md#valuestoreutils-properties) · [Exact types](../README.md#properties) · [All pages](README.md)

Decide if upper and lower case matter in a key, and how much JSON text the store reads.

Set both properties in the Property Grid at design time, or in the automation before you add data. Each component that you
drag onto the design surface begins empty.

**On this page:** [CaseSensitiveKeys](#casesensitivekeys) · [MaximumInputCharacters](#maximuminputcharacters)

## CaseSensitiveKeys

Tells if `Name` and `name` are two different keys. It is `false` when you do not set it: they are then the same key.

**Example.** The automation stores two fields of a host screen whose names differ only in case.

```csharp
var store = new ValueStoreUtils { CaseSensitiveKeys = true };
store.SetString("Name", "Upper", out string message);
store.SetString("name", "Lower", out message);
// Both entries exist independently.
```

A change keeps the existing entries, and puts them in a new map with the new rule. `FindKeysJson` follows this setting too.

**Limits**

- **A change from `true` to `false` can lose entries, without a message.** Keys that differ only in case become one entry,
  with one of the values. Do not rely on which value stays: it is not always the one that you set last. Set the property one
  time, before you add data that could collide.
- **Reading or setting it can throw.** After `Dispose`, both throw `ObjectDisposedException`, because a property cannot
  return `false`. That stops the automation. No method replaces the property, so do not use it after `Dispose`.
- **Case in nested levels depends on what made the level.** Levels from JSON (`SetJson`, `Merge`, `TryLoadFromJson`) always
  ignore case. Levels that [`SetPath`](Path.md#setpath) makes follow this property at that moment. A later change rebuilds
  only the top level.

## MaximumInputCharacters

The longest JSON text, in characters, that `SetJson`, `Merge` and `TryLoadFromJson` read.

It is 10,000,000 when you do not set it. `0` means that default too, and a negative number means no limit. A longer text
gives `false` with a message, and the store stays as it was.

**Example.** The answer of a web service is never longer than a few pages. The automation refuses anything larger.

```csharp
var store = new ValueStoreUtils { MaximumInputCharacters = 100_000 };
bool ok = store.TryLoadFromJson(responseText, true, out int loadedCount, out string message);
```

**Limits**

- **Text at the default limit can use several hundred MB of memory** while it is read. Use a lower number when the text is not
  yours. A negative number removes this protection.
- It limits only the text that these three methods read. There is no limit on the number of entries, or on a value that the
  automation stores itself with `SetValue`, `SetPath` or `TryLoadFromObject`.
- An export of [`TryGetJson`](Json.md#trygetjson) can be longer than this number. `TryLoadFromJson` then refuses it.
