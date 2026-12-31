# Get

[Find a method](../../../CrossReference.md#jsonutils-get) · [Exact signatures](../README.md#get) · [All pages](README.md)

Extract a JSONPath value as a specific .NET type (`string`, `int`, `bool`, `double`, or `DateTime`) so an automation can use it directly in arithmetic, a date comparison, or a Boolean branch without a separate parse step.

**For every method on this page**

- Every method returns `true` or `false`, sets `message` when it returns `false`, and never throws.
- Each method fails (`false` with a message) rather than silently coercing when the resolved value cannot convert to the requested type.
- **Do not build `path` from data that you do not trust.** A filter inside a filter reads the document again for each element, and the limits do not bound the running time of a JSONPath.
- JSON inputs are bounded by `MaximumInputCharacters` (default 10,000,000) and 64 nesting levels. `path` may be at most 4,096 characters, and one regular expression match in a JSONPath filter (`=~`) may take at most one second. See [Limits](../README.md#limits) and [JSONPath syntax](../README.md#jsonpath-syntax).

**On this page:** [TryGetStringValue](#trygetstringvalue) · [TryGetIntValue](#trygetintvalue) · [TryGetBoolValue](#trygetboolvalue) · [TryGetDoubleValue](#trygetdoublevalue) · [TryGetDateTimeValue](#trygetdatetimevalue)

## TryGetStringValue

Extracts a scalar value at a JSONPath as a `string`, failing if the path points to an object or array.

**In:** json, path

**Out:** value

**Example.** Read a customer name as a string, ensuring the field is a scalar value rather than a nested JSON object or array.

```csharp
string document = "{\"customer\":{\"name\":\"Ada\"},\"tags\":[\"vip\"]}";
json.TryGetStringValue(document, "customer.name", out string name, out string message); // true, name == "Ada"
json.TryGetStringValue(document, "tags", out string tags, out message);                 // false - array cannot convert to string
```

**Limits**

- **How it differs from [`TryGetValueFromJson`](Core.md#trygetvaluefromjson):** `TryGetStringValue` converts the matched token to a `string` (`token.Value<string>()`), so it returns `false` when the path resolves to a JSON object or array. `TryGetValueFromJson` returns objects and arrays as indented JSON text instead. Both return invariant-culture text for numbers (`1.5`, never `1,5`) and preserve date-like strings as written (`DateParseHandling.None`).
- **JSON `null` returns `true` with `value == null`.** That is the same `value` as a failed call, so check the `bool` return value, `message`, or [`TryGetValueType`](Query.md#trygetvaluetype) to tell them apart.
- Output length is bounded by `MaximumOutputCharacters` (default 50,000,000). **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).

## TryGetIntValue

Extracts a value at a JSONPath as an `int`.

**In:** json, path

**Out:** value

**Example.** Read an integer line count and reject non-numeric or fractional values.

```csharp
string document = "{\"lineCount\":3,\"age\":\"thirty\",\"count\":1.9,\"exact\":2.0}";
json.TryGetIntValue(document, "lineCount", out int lineCount, out string message); // true, lineCount == 3
json.TryGetIntValue(document, "age", out int age, out message);                    // false - "thirty" isn't a parseable number
json.TryGetIntValue(document, "count", out int count, out message);                // false - fractional number is not rounded
json.TryGetIntValue(document, "exact", out int exact, out message);                // true, exact == 2
```

**Limits**

- **Does not round.** A number with a fractional part such as `1.9` returns `false`; a whole-valued float such as `2.0` succeeds and gives `2`.
- Values that cannot convert to `int` (such as `"thirty"`, `null`, objects, arrays, or out-of-range numbers) return `false` with `value == 0`.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).

## TryGetBoolValue

Extracts a value at a JSONPath as a `bool`.

**In:** json, path

**Out:** value

**Example.** Check an approval flag directly in a Boolean branch.

```csharp
string document = "{\"approved\":true}";
json.TryGetBoolValue(document, "approved", out bool approved, out string message); // true, approved == true
```

**Limits**

- Values that cannot convert to `bool` return `false` with `value == false`.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).

## TryGetDoubleValue

Extracts a finite value at a JSONPath as a `double`.

**In:** json, path

**Out:** value

**Example.** Read an invoice total as a `double` for arithmetic.

```csharp
string document = "{\"invoiceTotal\":1042.50}";
json.TryGetDoubleValue(document, "invoiceTotal", out double total, out string message); // true, total == 1042.50
```

**Limits**

- **Only finite numbers succeed.** Returns `false` for non-finite numeric text such as `"NaN"`, `"Infinity"`, or `"-Infinity"`, as well as unquoted `NaN`, `Infinity`, or numbers too large for `double` (`1e999999`).
- Values that cannot convert to `double` return `false` with `value == 0`.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).

## TryGetDateTimeValue

Extracts a value at a JSONPath as a `DateTime`.

**In:** json, path

**Out:** value

**Example.** Parse an ISO-8601 timestamp string into a `DateTime` for date comparisons.

```csharp
string document = "{\"receivedUtc\":\"2026-02-20T08:30:00Z\"}";
json.TryGetDateTimeValue(document, "receivedUtc", out DateTime receivedUtc, out string message); // parsed to a DateTime
```

**Limits**

- Parses date-like string values into a `DateTime` on demand even though `JsonUtils` disables Newtonsoft's automatic date detection (`DateParseHandling.None`) when reading JSON. Values that cannot convert to `DateTime` return `false` with `value == DateTime.MinValue`.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).
