# Array

[Find a method](../../../CrossReference.md#jsonutils-array) · [Exact signatures](../README.md#array) · [All pages](README.md)

Remove values, count or append array elements, and filter or sort arrays of objects by a field.

**For every method on this page**

- Every method returns `true` or `false`, sets `message` when it returns `false`, and never throws.
- **Do not build `path` from data that you do not trust.** A filter inside a filter reads the document again for each element, and the limits do not bound the running time of a JSONPath.
- JSON inputs are bounded by `MaximumInputCharacters` (default 10,000,000) and 64 nesting levels, `path` by 4,096 characters, and one regex match in a JSONPath filter (`=~`) by one second. See [Limits](../README.md#limits) and [JSONPath syntax](../README.md#jsonpath-syntax).

**On this page:** [TryRemoveValueFromJson](#tryremovevaluefromjson) · [TryGetArrayLength](#trygetarraylength) · [TryAppendToJsonArray](#tryappendtojsonarray) · [TryFilterJsonArrayByField](#tryfilterjsonarraybyfield) · [TrySortJsonArrayByField](#trysortjsonarraybyfield)

## TryRemoveValueFromJson

Removes an existing object property or array element at a JSONPath.

**In:** json, path

**Out:** updatedJson

**Example.** Remove a temporary `"draft"` flag from an order object before submitting it.

```csharp
json.TryRemoveValueFromJson("{\"order\":{\"status\":\"open\",\"draft\":true}}", "order.draft", out string updatedJson, out string message);
// updatedJson == "{\"order\":{\"status\":\"open\"}}"
```

**Limits**

- Works for an object property or an array element identified by `path`; the path must resolve to an existing value, or the method returns `false`.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), `MaximumOutputCharacters` (default 50,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).

## TryGetArrayLength

Reports the element count of an array at a JSONPath.

**In:** json, path

**Out:** length

**Example.** Count how many items are currently in a shopping cart array.

```csharp
string cart = "{\"items\":[\"sku-1\",\"sku-2\"]}";
json.TryGetArrayLength(cart, "items", out int count, out string message);
// count == 2
```

**Limits**

- Fails (`false` with `length == 0`) if `path` does not resolve or resolves to a value that is not an array.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).

## TryAppendToJsonArray

Appends a JSON-fragment element to an array at a JSONPath.

**In:** json, path, valueJson

**Out:** updatedJson

**Example.** Append a new SKU string (passed as a quoted JSON fragment) to a cart array.

```csharp
string cart = "{\"items\":[\"sku-1\",\"sku-2\"]}";
json.TryAppendToJsonArray(cart, "items", "\"sku-3\"", out string updatedCart, out string message);
// updatedCart == "{\"items\":[\"sku-1\",\"sku-2\",\"sku-3\"]}"
```

**Limits**

- **`valueJson` is a JSON fragment, not a plain string.** A string element needs its own quotes in the argument (`"\"sku-3\""`), and an object element is a full JSON fragment (`"{\"sku\":\"C\",\"price\":25}"`). Fails if `path` does not resolve to an array or if `valueJson` is not a valid single JSON value.
- **The result is capped to what this component can read again.** Returns `false` when `updatedJson` would be nested deeper than 64 levels or longer than `MaximumInputCharacters` (default 10,000,000), as well as `MaximumOutputCharacters` (default 50,000,000), even if `json` and `valueJson` each fit on their own.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Both `json` and `valueJson` are checked against `MaximumInputCharacters` and 64 nesting levels; `path` is limited to 4,096 characters and one regex match (`=~`) to one second.

## TryFilterJsonArrayByField

Filters an array of objects to elements whose field matches a comparison.

**In:** json, path, fieldName, comparisonOperator, value

**Out:** filteredJson

**Example.** Keep only catalog items whose `price` is greater than 10.

```csharp
string catalog = "{\"items\":[{\"sku\":\"A\",\"price\":5},{\"sku\":\"B\",\"price\":15},{\"sku\":\"C\",\"price\":25}]}";

json.TryFilterJsonArrayByField(catalog, "items", "price", JsonComparisonOperator.GreaterThan, "10", out string filteredJson, out string message);
// filteredJson == "[{\"sku\":\"B\",\"price\":15},{\"sku\":\"C\",\"price\":25}]"
```

**Limits**

- **An element missing `fieldName` entirely is excluded under every operator, including `NotEquals`.** It is never treated as a match just because the field is absent. This is a deliberate asymmetry with [`TrySortJsonArrayByField`](#trysortjsonarraybyfield), which retains elements missing the sort field.
- **How values are compared:** `value` is always passed as plain text (`"10"`, not `10`). `Contains` always compares as case-sensitive strings (substring match). Every other operator compares numerically when both sides look like numbers (with `.` as the decimal separator and no group separator; whole numbers are compared exactly up to 400 digits), and falls back to case-insensitive ordinal string comparison otherwise (so a boolean field's `"True"`/`"False"` rendering matches a caller's lowercase `"true"`/`"false"`).
- Fails if `path` does not resolve to an array.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Bounded by `MaximumInputCharacters` (checked separately on `json` and `value`; 64 nesting levels), `MaximumResultCount` (default 100,000 filtered elements), `MaximumOutputCharacters` (default 50,000,000), 4,096-character `path`, and one second per regex filter match (`=~`).

## TrySortJsonArrayByField

Sorts an array of objects by a field's value.

**In:** json, path, fieldName, ascending

**Out:** sortedJson

**Example.** Sort catalog items from highest price to lowest.

```csharp
string catalog = "{\"items\":[{\"sku\":\"A\",\"price\":5},{\"sku\":\"B\",\"price\":15},{\"sku\":\"C\",\"price\":25}]}";

json.TrySortJsonArrayByField(catalog, "items", "price", ascending: false, out string sortedJson, out string message);
// sortedJson == "[{\"sku\":\"C\",\"price\":25},{\"sku\":\"B\",\"price\":15},{\"sku\":\"A\",\"price\":5}]"
```

**Limits**

- **An element missing `fieldName` is retained, not excluded.** This is a deliberate asymmetry with [`TryFilterJsonArrayByField`](#tryfilterjsonarraybyfield), which excludes elements missing the compared field.
- **The ascending order is always:** (1) elements with no value (the field is missing, `null`, or empty text), (2) numbers and texts that look like a number, by their value (`.` as the decimal separator and no group separator; whole numbers are compared exactly up to 400 digits), and (3) other text, using case-insensitive ordinal comparison (so `"True"`/`"False"` and `"true"`/`"false"` compare without regard to case). Descending is the reverse. Elements with equal values keep their input order.
- Fails if `path` does not resolve to an array.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Bounded by `MaximumInputCharacters` (default 10,000,000), `MaximumOutputCharacters` (default 50,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).
