# Query

[Find a method](../../../CrossReference.md#jsonutils-query) · [Exact signatures](../README.md#query) · [All pages](README.md)

Extract multiple matching values, inspect the kind of value at a path, and discover every path where a property name appears.

> [!WARNING]
> **Do not build a JSONPath from data that you do not trust.** A filter inside a filter reads the document again for each element, and the size and regex limits do not bound the total running time of a JSONPath.

**For every method on this page**

- Every method returns `true` or `false`, sets `message` when it returns `false`, and never throws.
- JSON inputs are bounded by `MaximumInputCharacters` (default 10,000,000) and 64 nesting levels. See [Limits](../README.md#limits) and [JSONPath syntax](../README.md#jsonpath-syntax).

**On this page:** [TryGetValuesFromJson](#trygetvaluesfromjson) · [TryGetValueType](#trygetvaluetype) · [TryFindPathsByName](#tryfindpathsbyname)

## TryGetValuesFromJson

Extracts every value matching a wildcard or filter JSONPath and joins them with a delimiter.

**In:** json, path, delimiter

**Out:** delimitedValues

**Example.** Extract every SKU from an order, and then only the SKUs whose price is above 10.

```csharp
string order = "{\"items\":[{\"sku\":\"A\",\"price\":5},{\"sku\":\"B\",\"price\":15},{\"sku\":\"C\",\"price\":25}]}";

json.TryGetValuesFromJson(order, "items[*].sku", ",", out string allSkus, out string message);
// allSkus == "A,B,C"

json.TryGetValuesFromJson(order, "items[?(@.price > 10)].sku", ",", out string expensiveSkus, out message);
// expensiveSkus == "B,C"
```

**Limits**

- **Returns `false` when nothing matches, on invalid JSON or path, or above a limit.** Unlike [`TryGetValueFromJson`](Core.md#trygetvaluefromjson) (which resolves a single value), this matches zero or more values and returns `false` when the path matches nothing, when the JSON or path is invalid, or when a limit is exceeded (`MaximumInputCharacters`, 64 nesting levels, 4,096-character `path`, one second per regex filter match `=~`, `MaximumResultCount` default 100,000, or `MaximumOutputCharacters` default 50,000,000).
- **Do not build `path` from data that you do not trust.** A filter inside a filter reads the document again for each element, and nothing bounds the total running time.
- **The delimiter is not escaped.** When a matched value contains `delimiter`, the joined list is ambiguous. Choose a delimiter that is not in the data, or read the whole array as JSON with [`TryGetValueFromJson`](Core.md#trygetvaluefromjson).
- **A matched JSON `null` contributes an empty string** to the joined result rather than being skipped, so it is indistinguishable from a genuinely empty string value at that position.
- Numbers are formatted independently of culture (`1.5`, never `1,5`). Date-like string values (such as `"2026-02-20T08:30:00Z"`) are read back byte-for-byte as written (`DateParseHandling.None`). Matched objects and arrays are formatted as indented JSON.

## TryGetValueType

Reports the kind of value at a JSONPath before deciding how to handle it.

**In:** json, path

**Out:** kind

**Example.** Check a field's shape when it can vary between documents (for example, sometimes a string, sometimes `null`, sometimes absent) before calling one of the [Get](Get.md) methods or [`TryGetValueFromJson`](Core.md#trygetvaluefromjson).

```csharp
string order = "{\"items\":[{\"sku\":\"A\",\"price\":5}]}";

json.TryGetValueType(order, "items[0].price", out JsonValueKind kind, out string message);
// true, kind == JsonValueKind.Number

json.TryGetValueType(order, "items[0].missingField", out kind, out message);
// false - the path didn't resolve to anything; kind == JsonValueKind.NotFound
```

**Limits**

- Returns `false` with `kind == JsonValueKind.NotFound` when the path does not resolve, on malformed JSON or an invalid path, or above a limit.
- **Do not build `path` from data that you do not trust** (nested JSONPath filters are not time-bounded). Also subject to `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, 4,096-character `path`, and one second per regex filter match (`=~`).

## TryFindPathsByName

Finds every path where a property with the exact given name exists, at any depth, joined with a delimiter.

**In:** json, name, delimiter

**Out:** paths

**Example.** Discover every path for `"sku"` in a document whose exact nesting depth or array structure varies between sources, then pass a returned path straight into [`TryGetValueFromJson`](Core.md#trygetvaluefromjson) or [`TrySetValueInJson`](Core.md#trysetvalueinjson).

```csharp
string document = "{\"sku\":\"root-level\",\"order\":{\"sku\":\"nested\",\"items\":[{\"sku\":\"a\"},{\"sku\":\"b\"}]}}";

json.TryFindPathsByName(document, "sku", ",", out string paths, out string message);
// paths == "sku,order.sku,order.items[0].sku,order.items[1].sku"
```

**Limits**

- **Exact property name only** (no wildcard or partial matching). Returns `false` when `name` is null or empty, or when no property with that name exists. Internally it searches via JSONPath's recursive-descent bracket syntax (`$..['name']`), not the dot form (`$..name`) shown in [JSONPath syntax](../README.md#jsonpath-syntax), because dot syntax silently matches nothing when `name` contains a character like `.` that dot syntax parses as a path separator. Bracket syntax handles any exact property name uniformly, including names containing dots, spaces, quotes, or backslashes.
- **Can return a path longer than 4,096 characters** (from very long property names). Other path-based methods on this component refuse paths longer than 4,096 characters, even when returned by `TryFindPathsByName`.
- **The delimiter is not escaped.** When a returned path contains `delimiter` (for example, a property name containing a comma), the joined list is ambiguous. Choose a delimiter that is not in the property names.
- Bounded by `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, `MaximumResultCount` (default 100,000 paths), and `MaximumOutputCharacters` (default 50,000,000).
