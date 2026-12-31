# ValueStoreAutomation

A Pega Robot Studio-ready component (`ValueStoreUtils`) for passing loosely-
typed data between RPA automation steps — screen-scrape results, business-
object fields, config values, work-item data — where values often arrive as
strings and need forgiving conversion to the type the automation actually
needs. Unlike `DataContractUtils`, there is no schema to define or seal: any key
can be set at any time. Like every component in this suite, its methods
report recoverable failures as `False` with a descriptive message instead of
throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `ValueStoreAutomation`
- Assembly: `ValueStoreAutomation`

See the [Documentation](Documentation/README.md) folder for worked examples
of each method category.

## ValueStoreUtils vs. DataContractUtils

Use `ValueStoreUtils` when the shape of your data isn't fixed up front, or
when values naturally arrive as strings/loosely-typed and you want forgiving
conversion plus dot-notation access into nested structures, with no
initialization/seal step in the way. If you want a validated contract
instead — known fields, enforced types, required/read-only/write-once/
sensitive rules — use
[`DataContractUtils`](../datacontractutils/README.md) — see the
[full comparison](../datacontractutils/README.md#datacontractutils-vs-valuestoreutils).

## Properties

Examples and limits: [Configuration](Documentation/Configuration.md)

| Property | Type | Description |
|---|---|---|
| `CaseSensitiveKeys` | `bool` | Whether keys use case-sensitive comparison. Default `False`. A change from `True` to `False` joins keys that differ only in case, so that entries are lost. **Can throw:** reading or setting it after `Dispose` throws `ObjectDisposedException`. |
| `MaximumInputCharacters` | `int` | The longest JSON text that `SetJson`, `Merge` and `TryLoadFromJson` read. Default 10,000,000; `0` means the default, a negative number means no limit. |

## Methods

### Core

Examples and limits: [Core](Documentation/Core.md)

| Method | Signature | Description |
|---|---|---|
| `SetValue` | `(string key, object value, out string message) : bool` | Sets a value for a key, creating or overwriting it. |
| `TryGetValue` | `(string key, out bool found, out object value, out string message) : bool` | Gets the raw value for a key. |
| `ContainsKey` | `(string key, out bool exists, out string message) : bool` | Checks whether a key is present. |
| `Remove` | `(string key, out bool removed, out string message) : bool` | Removes a key. |
| `Clear` | `(out int removedCount, out string message) : bool` | Removes every key. |
| `GetCount` | `(out int count, out string message) : bool` | Returns the current entry count. |
| `GetKeysJson` | `(out string keysJson, out string message) : bool` | Returns every key as a JSON array. |
| `GetKeys` | `(out string[] keys, out string message) : bool` | Returns every key as a string array, for direct iteration. |

### Set

Examples and limits: [Set](Documentation/Set.md)

| Method | Signature | Description |
|---|---|---|
| `SetString` | `(string key, string value, out string message) : bool` | Sets a typed entry. |
| `SetInt32` | `(string key, int value, out string message) : bool` | Sets a typed entry. |
| `SetInt64` | `(string key, long value, out string message) : bool` | Sets a typed entry. |
| `SetDouble` | `(string key, double value, out string message) : bool` | Sets a typed entry. |
| `SetDecimal` | `(string key, decimal value, out string message) : bool` | Sets a typed entry. |
| `SetBoolean` | `(string key, bool value, out string message) : bool` | Sets a typed entry. |
| `SetDateTime` | `(string key, DateTime value, out string message) : bool` | Sets a typed entry. |
| `SetGuid` | `(string key, Guid value, out string message) : bool` | Sets a typed entry. |
| `SetNull` | `(string key, out string message) : bool` | Sets an entry to null without removing the key. |
| `SetJson` | `(string key, string valueJson, out string message) : bool` | Validates and sets an entry from a JSON fragment; objects/arrays become nested structures. |

### Get (default-on-failure)

Examples and limits: [Get](Documentation/Get.md)

| Method | Signature | Description |
|---|---|---|
| `GetString` | `(string key, string defaultValue = null) : string` | Gets the value as a string. |
| `GetInt32` | `(string key, int defaultValue = 0) : int` | Gets the value as a number, converting from string/numeric sources. |
| `GetInt64` | `(string key, long defaultValue = 0L) : long` | Gets the value as a number, converting from string/numeric sources. |
| `GetDouble` | `(string key, double defaultValue = 0d) : double` | Gets the value as a number, converting from string/numeric sources. |
| `GetDecimal` | `(string key, decimal defaultValue = 0m) : decimal` | Gets the value as a number, converting from string/numeric sources. |
| `GetBoolean` | `(string key, bool defaultValue = false) : bool` | Accepts true/false, 1/0, and yes/no/y/n. |
| `GetDateTime` | `(string key, DateTime defaultValue = default, string format = null) : DateTime` | Optional exact parse format: text in another format gives `defaultValue`. |
| `GetGuid` | `(string key, Guid defaultValue = default) : Guid` | Parses from string if necessary. |

These never throw on their own: a missing key, a null value, or a failed
conversion all fall back to `defaultValue`. See
[Normal negative vs. operational failure](#normal-negative-vs-operational-failure)
below for why these don't use the `bool`/`out message` shape.

### Try Get

Examples and limits: [TryGet](Documentation/TryGet.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetString` | `(string key, out string value) : bool` | `True` only if the key was present and convertible. |
| `TryGetInt32` | `(string key, out int value) : bool` | `True` only if the key was present and convertible. |
| `TryGetInt64` | `(string key, out long value) : bool` | `True` only if the key was present and convertible. |
| `TryGetDouble` | `(string key, out double value) : bool` | `True` only if the key was present and convertible. |
| `TryGetDecimal` | `(string key, out decimal value) : bool` | `True` only if the key was present and convertible. |
| `TryGetBoolean` | `(string key, out bool value) : bool` | `True` only if the key was present and convertible. |
| `TryGetDateTime` | `(string key, out DateTime value) : bool` | `True` only if the key was present and convertible. |
| `TryGetGuid` | `(string key, out Guid value) : bool` | `True` only if the key was present and convertible. |
| `TryGetEnum` | `(string key, string enumTypeName, out bool found, out object value, out string message) : bool` | Parses a named enum type's member by name (case-insensitive) or number. Refuses what the enum does not define. |

### Helpers

Examples and limits: [Helpers](Documentation/Helpers.md)

| Method | Signature | Description |
|---|---|---|
| `IsEmpty` | `(string key, out bool isEmpty, out string message) : bool` | Missing, null, or blank/whitespace text. |
| `AddIfMissing` | `(string key, object value, out bool added, out string message) : bool` | Sets a value only if the key is not already present. |
| `RemoveAndGetValue` | `(string key, out bool found, out object value, out string message) : bool` | Removes a key and returns its value in one step. |
| `Merge` | `(string sourceJson, bool overwrite, out int mergedCount, out string message) : bool` | Merges a flat JSON object's top-level properties in. |
| `FindKeysJson` | `(string wildcardPattern, out string keysJson, out string message) : bool` | Keys matching a simple `*` wildcard pattern. Case follows `CaseSensitiveKeys`. |

### Path

Examples and limits: [Path](Documentation/Path.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetPathValue` | `(string path, out bool found, out object value, out string message) : bool` | Dot-notation get through nested structures. |
| `GetPathString` | `(string path, string defaultValue = null) : string` | Typed dot-notation get, default on any missing segment. |
| `GetPathInt32` | `(string path, int defaultValue = 0) : int` | Typed dot-notation get, default on any missing segment. |
| `GetPathBoolean` | `(string path, bool defaultValue = false) : bool` | Typed dot-notation get, default on any missing segment. |
| `GetPathDateTime` | `(string path, DateTime defaultValue = default) : DateTime` | Typed dot-notation get, default on any missing segment. |
| `SetPath` | `(string path, object value, out string message) : bool` | Dot-notation set, creating intermediate nested structures as needed. Replaces no value on the way, except null. |

### Json

Examples and limits: [Json](Documentation/Json.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetJson` | `(out string json, out string message) : bool` | Serializes the whole store to JSON. |
| `TryLoadFromJson` | `(string json, bool clearExisting, out int loadedCount, out string message) : bool` | Loads a JSON object's properties in. |
| `TryLoadFromObject` | `(object source, bool clearExisting, out int loadedCount, out string message) : bool` | Loads a POCO's public readable properties via reflection (shallow, atomic). |

## Typical workflow

```csharp
var store = new ValueStoreUtils();

store.SetString("CustomerName", "Acme Corp", out string message);
store.SetInt32("OrderId", 4471, out message);

int qty = store.GetInt32("Quantity", defaultValue: 0);
bool active = store.GetBoolean("IsActive");

// Nested structures via JSON
store.SetJson("Customer", "{\"Address\":{\"City\":\"Columbus\"}}", out message);
string city = store.GetPathString("Customer.Address.City"); // "Columbus"

// Round-trip through JSON
store.TryGetJson(out string json, out message);
var reloaded = new ValueStoreUtils();
reloaded.TryLoadFromJson(json, clearExisting: true, out int loadedCount, out message);
```

## Normal negative vs. operational failure

In this suite a public method never throws, and
a missing key is a normal outcome, not a failure:

- `TryGetValue`/`ContainsKey`/`Remove`/`TryGetPathValue` return `True` (the
  lookup completed) with `found`/`exists`/`removed` reporting the actual
  state and `message` staying `null`. They return `False` with a message only
  for a null or blank key, after `Dispose`, or for an unexpected exception.
- `GetString`/`GetInt32`/... and the `TryGetX` scalar converters intentionally
  skip the `bool`/`out message` shape: a missing key, a null value, and an
  unconvertible value are all indistinguishable "normal negative" outcomes
  for a screen-scraped or loosely-typed field, so they fall back to
  `defaultValue` (or `False` for the `TryGetX` family) rather than reporting
  an operational failure. This mirrors the standard's documented allowance
  for "a documented sentinel for normal absence."
- The 20 methods without a message are the 8 `Get...`, the 8 `TryGet...` for one
  type, and the 4 `GetPath...`. After `Dispose` they also give `defaultValue` or
  `False`, as for a missing key.

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **No schema.** Unlike `DataContractUtils`, any key can be set or retyped at any
  time; there is no `Initialize`/seal step. Use `DataContractUtils` instead when a
  fixed, validated contract is what you want.
- **The getters return the stored object itself.** A change to a nested
  object from `TryGetValue` or `TryGetPathValue` changes the store, outside its
  lock, and can make a cycle. `SetValue` keeps any object as it is, so no copy
  is made. Use `TryGetJson` for a copy.
- **There is no limit on the number of entries**, or on a value that the
  automation stores itself with `SetValue`, `SetPath` or `TryLoadFromObject`.
  Limit what goes into the store when the data is not yours.
- **Values are plain text**, in memory and in the text of `TryGetJson`, also
  passwords. `Dispose` drops the references; it does not overwrite the
  values. The messages of refused JSON and of `TryGetEnum` do not hold the
  value.
- **`CaseSensitiveKeys` throws after `Dispose`**, the getter and the setter. It is
  the only member that throws.
- **Members with their own limits.** Read them before you use the member:
  - Properties: [`CaseSensitiveKeys`](Documentation/Configuration.md#casesensitivekeys), [`MaximumInputCharacters`](Documentation/Configuration.md#maximuminputcharacters)
  - Core: [`SetValue`](Documentation/Core.md#setvalue), [`TryGetValue`](Documentation/Core.md#trygetvalue), [`Clear`](Documentation/Core.md#clear), [`GetKeysJson`](Documentation/Core.md#getkeys-getkeysjson), [`GetKeys`](Documentation/Core.md#getkeys-getkeysjson)
  - Set: [`SetDouble`](Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid), [`SetJson`](Documentation/Set.md#setjson)
  - Get (default-on-failure): [`GetString`](Documentation/Get.md#getstring), [`GetInt32`](Documentation/Get.md#getint32-getint64-getdouble-getdecimal), [`GetInt64`](Documentation/Get.md#getint32-getint64-getdouble-getdecimal), [`GetDouble`](Documentation/Get.md#getint32-getint64-getdouble-getdecimal), [`GetDecimal`](Documentation/Get.md#getint32-getint64-getdouble-getdecimal), [`GetBoolean`](Documentation/Get.md#getboolean), [`GetDateTime`](Documentation/Get.md#getdatetime), [`GetGuid`](Documentation/Get.md#getguid)
  - Try Get: [`TryGetString`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetInt32`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetInt64`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetDouble`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetDecimal`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetBoolean`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetDateTime`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetGuid`](Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid), [`TryGetEnum`](Documentation/TryGet.md#trygetenum)
  - Helpers: [`IsEmpty`](Documentation/Helpers.md#isempty), [`AddIfMissing`](Documentation/Helpers.md#addifmissing), [`RemoveAndGetValue`](Documentation/Helpers.md#removeandgetvalue), [`Merge`](Documentation/Helpers.md#merge)
  - Path: [`TryGetPathValue`](Documentation/Path.md#trygetpathvalue), [`GetPathString`](Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime), [`GetPathInt32`](Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime), [`GetPathBoolean`](Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime), [`GetPathDateTime`](Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime), [`SetPath`](Documentation/Path.md#setpath)
  - Json: [`TryGetJson`](Documentation/Json.md#trygetjson), [`TryLoadFromJson`](Documentation/Json.md#tryloadfromjson), [`TryLoadFromObject`](Documentation/Json.md#tryloadfromobject)
