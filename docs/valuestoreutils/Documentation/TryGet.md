# TryGet

[Find a method](../../../CrossReference.md#valuestoreutils-try-get) · [Exact signatures](../README.md#try-get) · [All pages](README.md)

Read a value with the type that you need, and see if there was one. Use these when the automation must do something else when
there is no value. The [Get](Get.md) methods give a default value instead.

**For every method on this page, except `TryGetEnum`**

- **There is no message.** A missing key, a null value and a value that cannot be converted all give `false`, and you cannot see
  which one it was. Why this is so: [Normal negative vs. operational failure](../README.md#normal-negative-vs-operational-failure).
- After `Dispose` you get `false` too, as for a missing key.
- They convert in the same way as the [Get](Get.md) methods.

**On this page:** [TryGetString, TryGetInt32, TryGetInt64, TryGetDouble, TryGetDecimal, TryGetBoolean, TryGetDateTime, TryGetGuid](#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) · [TryGetEnum](#trygetenum)

## TryGetString, TryGetInt32, TryGetInt64, TryGetDouble, TryGetDecimal, TryGetBoolean, TryGetDateTime, TryGetGuid

Each one reads a value of the type in its name, and returns `true` when there was a value that could be converted.

**In:** key

**Out:** value. Returns `true` when there was a value that could be converted. No message.

**Example.** The automation goes on only when the screen gave a usable quantity.

```csharp
if (store.TryGetInt32("Quantity", out int quantity))
{
    // quantity is valid
}
```

The others work in the same way:

```csharp
bool hasName = store.TryGetString("CustomerName", out string name);
bool hasTracking = store.TryGetInt64("TrackingNumber", out long tracking);
bool hasWeight = store.TryGetDouble("Weight", out double weight);
bool hasTotal = store.TryGetDecimal("Total", out decimal total);
bool hasFlag = store.TryGetBoolean("IsActive", out bool active);
bool hasDate = store.TryGetDateTime("DueDate", out DateTime due);
bool hasId = store.TryGetGuid("RequestId", out Guid requestId);
```

**Limits**

- **`false` does not say why:** the key is missing, the value is null, the conversion failed, or the component is disposed. Use
  [`ContainsKey`](Core.md#containskey) when the difference matters. `value` is then null, zero, `false`, January 1 of the year 1
  or a Guid of zeros.
- `TryGetString`: A nested structure or a list gives `true`, with the name of its .NET type and not its content.
- `TryGetInt32`, `TryGetInt64`: **A stored number with a fraction is rounded, and the result is `true`.** A half goes to the even
  number: 1.5 gives 2, and 2.5 gives 2 too. The text `"1.5"` gives `false`, and so does a number that is too large for the type.
- `TryGetDouble`, `TryGetDecimal`: **In text, a comma is accepted only between groups of three digits**, as a thousands separator.
  `"1,234"` gives 1234 with `true`, but the texts `"1,5"`, `"12,34"`, `"0,125"` and `"1,"` give `false` with 0. A decimal comma cannot
  be told apart from a thousands separator when exactly three digits follow it: `"1,500"` still gives 1500 with `true`. The dot is
  always the decimal point, so `"1.234"` is 1.234 and `"1.234,56"` gives `false`.
- `TryGetBoolean`: It accepts only a Boolean, `true` and `false`, `1` and `0`, and `yes`, `no`, `y` and `n`, in upper or lower case.
- `TryGetDateTime`: **The month comes first.** `03/04/2026` is March 4, also on a computer that writes the day first. You cannot
  give a format here: use [`GetDateTime`](Get.md#getdatetime) for that. Text with a time zone is changed to the local time of the
  computer, and text with only a time gives that time today.

## TryGetEnum

Reads a value as a member of an enum type that you name. This one has a `message`.

It reads the name of a member, in upper or lower case, or its number. A value that is already of the enum type is returned as it
is.

**In:** key, enumTypeName

**Out:** found, value

**Example.** The screen gave the status as text, and the next step needs the enum.

```csharp
store.TryGetEnum("Status", typeof(OrderStatus).AssemblyQualifiedName,
    out bool found, out object status, out string message);
```

**Limits**

- **Use only a type name that you trust**, which you write in the automation at design time. Never take `enumTypeName` from data:
  it chooses the code that runs. `JsonUtils.TryDeserializeObject` has the same rule for its `typeName`.
- Give the full name with the assembly, as in the example, for an enum of your own. A name that is not found gives `false` with a
  message, also when the key is missing.
- A missing key and a null value are normal results: `true`, with `found` = `false`.
- **It refuses what the enum does not define**: a number such as `99`, or a list such as `Monday,Tuesday` for `DayOfWeek`. An enum
  with `[Flags]` also takes combinations of its members.
- When the text is not a member of the enum, `message` names the key and the enum type, and not the value.
