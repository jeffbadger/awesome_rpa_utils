# Set

[Find a method](../../../CrossReference.md#valuestoreutils-set) · [Exact signatures](../README.md#set) · [All pages](README.md)

Store a value with the type that it has, or a whole structure from JSON.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- Each one makes the key when it is missing, and replaces the value when it is there. There is no separate step to declare a
  key, as `DataContractUtils` has.
- A null or blank key is refused.

**On this page:** [SetString, SetInt32, SetInt64, SetDouble, SetDecimal, SetBoolean, SetDateTime, SetGuid](#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) · [SetNull](#setnull) · [SetJson](#setjson)

## SetString, SetInt32, SetInt64, SetDouble, SetDecimal, SetBoolean, SetDateTime, SetGuid

Each one stores a value of the type in its name. For another type, use [`SetValue`](Core.md#setvalue).

**In:** key, value

**Out:** nothing besides the result and `message`

**Example.** The automation stores the fields of an order, each with its own type.

```csharp
store.SetString("CustomerName", "Acme Corp", out string message);
store.SetInt32("OrderId", 4471, out message);
store.SetInt64("TrackingNumber", 9400111899223L, out message);
store.SetDouble("Weight", 12.75, out message);
store.SetDecimal("Total", 199.95m, out message);
store.SetBoolean("IsActive", true, out message);
store.SetDateTime("DueDate", DateTime.UtcNow, out message);
store.SetGuid("RequestId", Guid.NewGuid(), out message);
```

**Limits**

- `SetDouble`: It refuses NaN and Infinity, because JSON cannot write them.

## SetNull

Makes the value of a key null, and keeps the key. [`Remove`](Core.md#remove) removes the key too.

**In:** key

**Out:** nothing besides the result and `message`

**Example.** The automation read the field, and it was empty. The key stays, so that a later step knows that it was read.

```csharp
store.SetNull("MiddleName", out string message);
```

## SetJson

Checks JSON text, and stores it under a key. An object or a list becomes a nested structure.

The JSON can be an object, a list, a text, a number, `true`, `false` or `null`. Read the parts of an object with
[a path](Path.md).

**In:** key, valueJson

**Out:** nothing besides the result and `message`

**Example.** The automation stores an address as one value, and reads one part of it.

```csharp
store.SetJson("Address", "{\"City\":\"Columbus\",\"Zip\":\"43215\"}", out string message);
string city = store.GetPathString("Address.City");        // "Columbus"
```

**Limits**

- **It refuses JSON that is too long, too deep or has a number that is too large.** The store then stays as it was:
  - text longer than [`MaximumInputCharacters`](Configuration.md#maximuminputcharacters). Text at the default limit can use
    several hundred MB of memory while it is read.
  - more than 63 nested levels of objects and lists. The store has at most 64 levels, and is itself level 1.
  - a number too large for a Double, such as `1e999`.
- **A very long number can lose digits.** A number that a Double would change, such as `12345678901234567890123` or
  `0.1234567890123456789`, is stored as a Decimal and keeps its digits. A number that a Decimal cannot hold either (more than
  about 28 digits, or a very small one) is a Double and loses digits. Send it as text, in quotes, to keep it.
- **Names in the JSON always ignore case**, also when `CaseSensitiveKeys` is `true`. Of names that are the same, or differ only
  in case, the last one wins.
