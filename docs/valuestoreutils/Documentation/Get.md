# Get

[Find a method](../../../CrossReference.md#valuestoreutils-get-default-on-failure) · [Exact signatures](../README.md#get-default-on-failure) · [All pages](README.md)

Read a value with the type that you need. When there is no usable value, you get `defaultValue`.

**For every method on this page**

- **There is no message.** A missing key, a null value and a value that cannot be converted all give `defaultValue`, and you
  cannot see which one it was. Why this is so: [Normal negative vs. operational failure](../README.md#normal-negative-vs-operational-failure).
- After `Dispose` you get `defaultValue` too, as for a missing key.
- When the automation must know if there was a real value, use [TryGet](TryGet.md).
- Numbers and dates in text are read in the same way on every computer, whatever the language of Windows: `1.5` is one and a
  half, and `03/04/2026` is March 4.

**On this page:** [GetString](#getstring) · [GetInt32, GetInt64, GetDouble, GetDecimal](#getint32-getint64-getdouble-getdecimal) · [GetBoolean](#getboolean) · [GetDateTime](#getdatetime) · [GetGuid](#getguid)

## GetString

Reads a value as text. Another type is converted to text.

**In:** key [defaultValue = null]

**Out:** returns the text, or `defaultValue`. No message.

**Example.** The automation types the order number into a form. It was stored as a number.

```csharp
string orderId = store.GetString("OrderId", defaultValue: "");      // "4471"
```

**Limits**

- **It does not say why you get `defaultValue`:** the key is missing, the value is null, the conversion failed, or the component
  is disposed.
- An empty text is a value, so you get the empty text and not `defaultValue`.
- A nested structure or a list gives the name of its .NET type, not its content. Use [a path](Path.md) for one part of it.

## GetInt32, GetInt64, GetDouble, GetDecimal

Each one reads a number of the type in its name, from a number or from text.

**In:** key [defaultValue = 0] (`0L`, `0d` or `0m` for the other types)

**Out:** returns the number, or `defaultValue`. No message.

**Example.** The automation reads the numbers of an order. The screen gave them as text.

```csharp
int quantity = store.GetInt32("Quantity", defaultValue: 0);
long tracking = store.GetInt64("TrackingNumber");
double weight = store.GetDouble("Weight");
decimal total = store.GetDecimal("Total", defaultValue: -1m);      // -1 shows that there was no usable total
```

**Limits**

- **They do not say why you get `defaultValue`:** the key is missing, the value is null, the conversion failed, or the component
  is disposed. A `0` can thus be a real zero or no value.
- `GetInt32`, `GetInt64`: **A stored number with a fraction is rounded, without a message.** A half goes to the even number: 1.5
  gives 2, and 2.5 gives 2 too. The text `"1.5"` is not rounded: it gives `defaultValue`.
- `GetInt32`, `GetInt64`: A number that is too large for the type gives `defaultValue`. So does text with a comma, such as
  `"1,234"`.
- `GetDouble`, `GetDecimal`: **In text, a comma is accepted only between groups of three digits**, as a thousands separator.
  `"1,234"` gives 1234 and `"1,234.56"` gives 1234.56, but the texts `"1,5"`, `"12,34"`, `"0,125"` and `"1,"` give `defaultValue`.
  A decimal comma cannot be told apart from a thousands separator when exactly three digits follow it: `"1,500"` still gives 1500.
  The dot is always the decimal point, so `"1.234"` is 1.234 and `"1.234,56"` gives `defaultValue`. Text with a currency sign gives
  `defaultValue`.

## GetBoolean

Reads a value as `true` or `false`, from many ways to write it.

**In:** key [defaultValue = false]

**Out:** returns `true` or `false`, or `defaultValue`. No message.

**Example.** The automation reads a check box that the screen shows as `Y` or `N`.

```csharp
bool active = store.GetBoolean("IsActive");
```

It accepts a Boolean, `true` and `false`, `1` and `0`, and `yes`, `no`, `y` and `n`, in upper or lower case. That covers most
of what you find in check boxes and flags of a screen.

**Limits**

- **It does not say why you get `defaultValue`:** the key is missing, the value is null, the value is not in the list above, or
  the component is disposed. A `false` can thus be a real `false` or no value.
- Other words and numbers give `defaultValue`, such as `on`, `X` or `2`.

## GetDateTime

Reads a value as a date and time, in one exact format if you want.

**In:** key [defaultValue = default] [format = null]

**Out:** returns the date, or `defaultValue`. No message.

**Example.** The host screen shows the date as `20261230`.

```csharp
DateTime hostDate = store.GetDateTime("HOST_DATE", format: "yyyyMMdd");
```

With a `format`, it reads only text in exactly that format. Without one, or with an empty one, it tries the usual ways to write
a date. A stored `DateTime` is returned as it is.

**Limits**

- **It does not say why you get `defaultValue`:** the key is missing, the value is null, the text is not a date or is in another
  format, or the component is disposed. When you give no `defaultValue`, you get January 1 of the year 1.
- **Without a `format`, the month comes first.** `03/04/2026` is March 4, also on a computer that writes the day first, and
  `13/04/2026` gives `defaultValue`. Give a `format` when the text comes from a screen.
- Without a `format`, text with only a time gives that time today. Text with a time zone, such as `2026-12-30T10:00:00Z`, is
  changed to the local time of the computer.

## GetGuid

Reads a value as a Guid, from a Guid or from text.

**In:** key [defaultValue = default]

**Out:** returns the Guid, or `defaultValue`. No message.

**Example.** The automation sends the ID of the request with each call.

```csharp
Guid requestId = store.GetGuid("RequestId");
if (requestId == Guid.Empty) Log("no usable request ID");
```

**Limits**

- **It does not say why you get `defaultValue`:** the key is missing, the value is null, the text is not a Guid, or the component
  is disposed. When you give no `defaultValue`, you get a Guid of zeros.
