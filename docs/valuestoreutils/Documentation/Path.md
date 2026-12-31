# Path

[Find a method](../../../CrossReference.md#valuestoreutils-path) · [Exact signatures](../README.md#path) · [All pages](README.md)

Read or write one value inside a nested structure with a path, such as `Customer.Address.City`. You do not have to open each
level yourself.

Nested structures come from [`SetJson`](Set.md#setjson), [`Merge`](Helpers.md#merge),
[`TryLoadFromJson`](Json.md#tryloadfromjson) and [`SetPath`](#setpath).

**For every method on this page**

- **A part of the path that is missing is a normal result when you read.** `TryGetPathValue` returns `true` with `found` =
  `false`, and the `GetPath...` methods return `defaultValue`.
- **Case depends on what made the level.** Levels from JSON always ignore case. Levels that `SetPath` makes follow
  [`CaseSensitiveKeys`](Configuration.md#casesensitivekeys) at that moment. A later change of that property changes only the top
  level.
- **A key with a dot cannot be reached by a path**, such as `with.dot`.
- A path goes only through nested structures. It cannot take one item from a list, or a property of an object that you stored with
  `SetValue`.
- JSON can have an empty name (`""`). The key methods refuse such a key, and `SetPath` refuses it as a part, but a path can read it.

**On this page:** [TryGetPathValue](#trygetpathvalue) · [GetPathString, GetPathInt32, GetPathBoolean, GetPathDateTime](#getpathstring-getpathint32-getpathboolean-getpathdatetime) · [SetPath](#setpath)

## TryGetPathValue

Reads the value at a path as it is, without conversion.

**In:** path

**Out:** found, value

**Example.** The automation checks if the customer has an address.

```csharp
store.TryGetPathValue("Customer.Address", out bool found, out object value, out string message);
if (!found) Log("no address");
```

**Limits**

- **It returns the stored object itself, not a copy.** A change to a nested object changes the store, outside its lock, and can
  make an object that refers to itself. Use [`TryGetJson`](Json.md#trygetjson) for a copy.
- An empty path is not an error: `true`, with `found` = `false`.
- A key with a dot, an item of a list, and a property of your own object cannot be reached.

## GetPathString, GetPathInt32, GetPathBoolean, GetPathDateTime

Each one reads the value at a path with the type in its name. When there is no usable value, you get `defaultValue`.

They convert as [`GetString`](Get.md#getstring), [`GetInt32`](Get.md#getint32-getint64-getdouble-getdecimal),
[`GetBoolean`](Get.md#getboolean) and [`GetDateTime`](Get.md#getdatetime) do.

**In:** path [defaultValue = null] (`0`, `false` or `default` for the other types)

**Out:** returns the value, or `defaultValue`. No message.

**Example.** The automation reads some details of a customer that came as JSON.

```csharp
string city = store.GetPathString("Customer.Address.City");                 // "Columbus"
int age = store.GetPathInt32("Customer.Age", defaultValue: 0);
bool vip = store.GetPathBoolean("Customer.IsVip");
DateTime since = store.GetPathDateTime("Customer.Since", defaultValue: DateTime.Today);
```

**Limits**

- **They do not say why you get `defaultValue`:** a part of the path is missing, the value is null, the conversion failed, or the
  component is disposed. Why this is so: [Normal negative vs. operational failure](../README.md#normal-negative-vs-operational-failure).
  Use [`TryGetPathValue`](#trygetpathvalue) when the difference matters.
- A key with a dot, an item of a list, and a property of your own object cannot be reached: you get `defaultValue`.
- `GetPathString`: A nested structure or a list gives the name of its .NET type, not its content.
- `GetPathInt32`: **A stored number with a fraction is rounded, without a message**: 1.5 gives 2, and 2.5 gives 2 too. The text
  `"1.5"` gives `defaultValue`.
- `GetPathBoolean`: Only a Boolean, `true` and `false`, `1` and `0`, and `yes`, `no`, `y` and `n` are read. Everything else gives
  `defaultValue`.
- `GetPathDateTime`: **The month comes first**: `03/04/2026` is March 4. You cannot give a format here. Text with a time zone is
  changed to the local time of the computer, and text with only a time gives that time today.

## SetPath

Sets the value at a path, and makes the levels that are missing.

**In:** path, value

**Out:** nothing besides the result and `message`

**Example.** The automation builds an address. It does not have to make `Customer` or `Customer.Address` first.

```csharp
store.SetPath("Customer.Address.City", "Columbus", out string message);
store.SetPath("Customer.Address.Zip", "43215", out message);
```

**Limits**

- **It does not replace a value on the way**, such as a text, a number or a list. It returns `false`, and you must remove that value
  first. Only a null on the way is replaced.
- A path has at most 64 parts, because the store has at most 64 levels. No part can be empty or blank: `a..b`, `.a` and `a.` are
  refused.
- **It refuses NaN and Infinity**, because JSON cannot write them. A NaN or Infinity inside an object is not checked, and
  [`TryGetJson`](Json.md#trygetjson) then fails.
- When it refuses something, nothing changes.
- New levels follow [`CaseSensitiveKeys`](Configuration.md#casesensitivekeys) at that moment. Levels from JSON always ignore case.
- It keeps an object as it is, and makes no copy, as [`SetValue`](Core.md#setvalue) does.
