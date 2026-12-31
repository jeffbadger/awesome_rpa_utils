# JsonAutomation

A Pega Robot Studio-ready component (`JsonUtils`) for reading, updating,
validating, and transforming JSON via real JSONPath, as a full replacement
for the native `Json` component's dot-notation-only path support. Like every
component in this suite, its methods report recoverable failures as `False`
with a descriptive message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `JsonAutomation`
- Assembly: `JsonAutomation`

See the [Documentation](Documentation/README.md) folder for real-world usage
examples and limits of every property and method category.

## Methods

### Core

Examples and limits: [Core](Documentation/Core.md)

| Method | Signature | Description |
|---|---|---|
| `TryDeserializeObject` | `(string json, string typeName, out object result, out string message) : bool` | Deserializes a JSON string into an instance of the named .NET type. The type name chooses the code that runs: never take it from data. |
| `TrySerializeObject` | `(object value, out string json, out string message) : bool` | Serializes an object to JSON. |
| `TryGetValueFromJson` | `(string json, string path, out string value, out string message) : bool` | Extracts a single value at a JSONPath. |
| `TrySetValueInJson` | `(string json, string path, string value, out string updatedJson, out string message) : bool` | Updates a value at an existing JSONPath. |

### Validation

Examples and limits: [Validation](Documentation/Validation.md)

| Method | Signature | Description |
|---|---|---|
| `IsValidJson` | `(string json, out string message) : bool` | Checks whether text is well-formed JSON. |

### Get

Examples and limits: [Get](Documentation/Get.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetStringValue` | `(string json, string path, out string value, out string message) : bool` | Extracts a value as a string. |
| `TryGetIntValue` | `(string json, string path, out int value, out string message) : bool` | Extracts a value as an int. |
| `TryGetBoolValue` | `(string json, string path, out bool value, out string message) : bool` | Extracts a value as a bool. |
| `TryGetDoubleValue` | `(string json, string path, out double value, out string message) : bool` | Extracts a value as a double. |
| `TryGetDateTimeValue` | `(string json, string path, out DateTime value, out string message) : bool` | Extracts a value as a DateTime. |

### Query

Examples and limits: [Query](Documentation/Query.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetValuesFromJson` | `(string json, string path, string delimiter, out string delimitedValues, out string message) : bool` | Extracts every value matching a JSONPath, delimited. |
| `TryGetValueType` | `(string json, string path, out JsonValueKind kind, out string message) : bool` | Reports the kind of value at a JSONPath. |
| `TryFindPathsByName` | `(string json, string name, string delimiter, out string paths, out string message) : bool` | Finds every path where a property with the given name exists, at any depth, delimited. |

### Array

Examples and limits: [Array](Documentation/Array.md)

| Method | Signature | Description |
|---|---|---|
| `TryRemoveValueFromJson` | `(string json, string path, out string updatedJson, out string message) : bool` | Removes a value at a JSONPath. |
| `TryGetArrayLength` | `(string json, string path, out int length, out string message) : bool` | Reports an array's element count. |
| `TryAppendToJsonArray` | `(string json, string path, string valueJson, out string updatedJson, out string message) : bool` | Appends an element to an array. |
| `TryFilterJsonArrayByField` | `(string json, string path, string fieldName, JsonComparisonOperator comparisonOperator, string value, out string filteredJson, out string message) : bool` | Filters an array to elements matching a field comparison. |
| `TrySortJsonArrayByField` | `(string json, string path, string fieldName, bool ascending, out string sortedJson, out string message) : bool` | Sorts an array by a field's value. |

### Format

Examples and limits: [Format](Documentation/Format.md)

| Method | Signature | Description |
|---|---|---|
| `TryPrettyPrintJson` | `(string json, out string formattedJson, out string message) : bool` | Reformats JSON with indentation. |
| `TryMinifyJson` | `(string json, out string minifiedJson, out string message) : bool` | Reformats JSON with whitespace removed. |

### Merge

Examples and limits: [Merge](Documentation/Merge.md)

| Method | Signature | Description |
|---|---|---|
| `TryMergeJson` | `(string baseJson, string overrideJson, out string mergedJson, out string message) : bool` | Merges two JSON objects; the second wins on conflicts. |

### Compare

Examples and limits: [Compare](Documentation/Compare.md)

| Method | Signature | Description |
|---|---|---|
| `TryDiffJson` | `(string json1, string json2, string delimiter, out bool areEqual, out string differingPaths, out string message) : bool` | Compares two JSON documents and reports differing paths. |

### Convert

Examples and limits: [Convert](Documentation/Convert.md)

| Method | Signature | Description |
|---|---|---|
| `TryConvertJsonToXml` | `(string json, string rootElementName, out string xml, out string message) : bool` | Converts JSON text to XML text. |
| `TryConvertXmlToJson` | `(string xml, out string json, out string message) : bool` | Converts XML text to JSON text. |

## JSONPath syntax

Path expressions use Newtonsoft.Json's JSONPath dialect:

- `order.status` — a property.
- `items[0].sku` — an array element's property.
- `items[*].sku` — every element's `sku` (use with `TryGetValuesFromJson`).
- `items[?(@.price > 10)].sku` — a filter expression (use with `TryGetValuesFromJson`).
- `$..sku` — recursive descent: every `sku` anywhere in the document.

## Typical workflow

Parse a JSON document, read a value via JSONPath, update it, and reformat
the result:

```csharp
var json = new JsonUtils();

// Read a value from a nested path
json.TryGetValueFromJson("{\"order\":{\"items\":[{\"sku\":\"ABC\"}]}}", "order.items[0].sku", out string sku, out string message);
// sku == "ABC"

// Update an existing value
json.TrySetValueInJson("{\"order\":{\"status\":\"open\"}}", "order.status", "closed", out string updatedJson, out message);
// updatedJson == "{\"order\":{\"status\":\"closed\"}}"

// Deserialize into a custom type - typeName is a string, not a generic parameter
json.TryDeserializeObject(updatedJson, typeof(MyOrderType).AssemblyQualifiedName, out object order, out message);
```

Merge two documents, diff the result against a baseline, and convert to XML:

```csharp
json.TryMergeJson("{\"status\":\"open\"}", "{\"status\":\"closed\",\"priority\":1}", out string merged, out message);
// merged == "{\"status\":\"closed\",\"priority\":1}"

json.TryDiffJson("{\"status\":\"open\"}", merged, ",", out bool areEqual, out string differingPaths, out message);
// areEqual == false, differingPaths == "status,priority"

json.TryConvertJsonToXml(merged, "order", out string xml, out message);
// xml == "<order><status>closed</status><priority>1</priority></order>"
```

`TryDeserializeObject`'s date-preservation guarantee does not extend to its
own code path — see [TryDeserializeObject](Documentation/Core.md#trydeserializeobject).

## Limits

Examples and limits: [Properties](Documentation/Properties.md)

| Property | Default | What it limits |
|---|---|---|
| `MaximumInputCharacters` | 10,000,000 | Each JSON or XML text, fragment or new value that a method reads. |
| `MaximumResultCount` | 100,000 | The matches, paths, differences or filtered elements of `TryGetValuesFromJson`, `TryFindPathsByName`, `TryDiffJson` and `TryFilterJsonArrayByField`. |
| `MaximumOutputCharacters` | 50,000,000 | The text that a method returns. |

`0` means the default and a negative number means no limit. A call over a limit returns `False`, and the message
names the property.

Fixed limits:

- JSON and XML may be nested at most 64 levels.
- A JSONPath may be at most 4096 characters long. `TryFindPathsByName` can return a longer path (from very long
  property names), which the other methods then refuse.
- One regular expression match in a JSONPath filter (`=~`) may take at most one second.
- One object that `TryConvertJsonToXml` converts may have at most 1,000 attributes (names that start with `@`).
- The JSON that `TryAppendToJsonArray` and `TryConvertXmlToJson` return is nested at most 64 levels, and at most
  `MaximumInputCharacters` long, so that this component can read it again. Repeated XML elements become an array, which
  is a level too.
- `message` is at most 1,000 characters, on one line.

The limits do not bound the running time of a JSONPath: a filter inside a filter reads the document again for each
element. **Do not build a JSONPath from data that you do not trust.**

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **The JSON must be one value.** Text after it (`{} x`, a second document) is refused.
- **The parser accepts more than standard JSON:** single quotes, names without quotes, comments, a comma at the end,
  and the numbers `010` (8) and `0x10` (16). `IsValidJson` accepts them too.
- **Numbers must be finite.** Every method that reads JSON refuses `1e999999`, and `NaN` or `Infinity` without quotes.
  In quotes they are normal text. See [`TryGetDoubleValue`](Documentation/Get.md#trygetdoublevalue) and
  [`TryDeserializeObject`](Documentation/Core.md#trydeserializeobject) for method-specific rules.
- **Numbers do not depend on the culture.** `TryGetValueFromJson` and `TryGetValuesFromJson` give `1.5` everywhere,
  never `1,5`. Filter and sort read numbers with `.` as the decimal separator and no group separator, and compare whole
  numbers up to 400 digits exactly.
- **A repeated property name:** the last one wins, except in [`TryConvertJsonToXml`](Documentation/Convert.md#tryconvertjsontoxml), which refuses the JSON.
- **The type name of [`TryDeserializeObject`](Documentation/Core.md#trydeserializeobject) chooses the code that runs.** Never take it from data.
- **Never throws.** Malformed JSON, a path that doesn't resolve, a limit exceeded, and a type
  mismatch at a resolved path (e.g. `TryGetIntValue` against a string) all
  return `False` with a descriptive message instead of throwing.
- **Newtonsoft.Json dependency.** This is the suite's second component (after
  `ServiceUtils`) with an external NuGet dependency. It's what makes real
  JSONPath — wildcards, recursive descent, filter expressions — possible
  without hand-rolling a path parser; the suite's other JSON handling
  elsewhere uses the BCL's `System.Text.Json`, which doesn't support JSONPath
  querying.
- **Date-like string values are read back exactly as written, never
  reformatted.** JSON is parsed with Newtonsoft's date auto-detection
  disabled (`DateParseHandling.None`), so a value like
  `"2026-02-20T08:30:00Z"` comes back from `TryGetValueFromJson`/
  `TryGetValuesFromJson` byte-for-byte identical to the source text instead
  of being silently reformatted into a culture-dependent .NET date string
  with the `Z`/timezone marker dropped. Typed getters like
  `TryGetDateTimeValue` are unaffected — they parse the string into a
  `DateTime` on demand regardless of this setting. This guarantee does not
  extend to [`TryDeserializeObject`](Documentation/Core.md#trydeserializeobject).
- **Members with their own limits.** Read them before you use the member:
  - Properties: [`MaximumInputCharacters`](Documentation/Properties.md#maximuminputcharacters-maximumresultcount-maximumoutputcharacters), [`MaximumResultCount`](Documentation/Properties.md#maximuminputcharacters-maximumresultcount-maximumoutputcharacters), [`MaximumOutputCharacters`](Documentation/Properties.md#maximuminputcharacters-maximumresultcount-maximumoutputcharacters)
  - Core: [`TryDeserializeObject`](Documentation/Core.md#trydeserializeobject), [`TrySerializeObject`](Documentation/Core.md#tryserializeobject), [`TryGetValueFromJson`](Documentation/Core.md#trygetvaluefromjson), [`TrySetValueInJson`](Documentation/Core.md#trysetvalueinjson)
  - Validation: [`IsValidJson`](Documentation/Validation.md#isvalidjson)
  - Get: [`TryGetStringValue`](Documentation/Get.md#trygetstringvalue), [`TryGetIntValue`](Documentation/Get.md#trygetintvalue), [`TryGetBoolValue`](Documentation/Get.md#trygetboolvalue), [`TryGetDoubleValue`](Documentation/Get.md#trygetdoublevalue), [`TryGetDateTimeValue`](Documentation/Get.md#trygetdatetimevalue)
  - Query: [`TryGetValuesFromJson`](Documentation/Query.md#trygetvaluesfromjson), [`TryGetValueType`](Documentation/Query.md#trygetvaluetype), [`TryFindPathsByName`](Documentation/Query.md#tryfindpathsbyname)
  - Array: [`TryRemoveValueFromJson`](Documentation/Array.md#tryremovevaluefromjson), [`TryGetArrayLength`](Documentation/Array.md#trygetarraylength), [`TryAppendToJsonArray`](Documentation/Array.md#tryappendtojsonarray), [`TryFilterJsonArrayByField`](Documentation/Array.md#tryfilterjsonarraybyfield), [`TrySortJsonArrayByField`](Documentation/Array.md#trysortjsonarraybyfield)
  - Format: [`TryPrettyPrintJson`](Documentation/Format.md#tryprettyprintjson-tryminifyjson), [`TryMinifyJson`](Documentation/Format.md#tryprettyprintjson-tryminifyjson)
  - Merge: [`TryMergeJson`](Documentation/Merge.md#trymergejson)
  - Compare: [`TryDiffJson`](Documentation/Compare.md#trydiffjson)
  - Convert: [`TryConvertJsonToXml`](Documentation/Convert.md#tryconvertjsontoxml), [`TryConvertXmlToJson`](Documentation/Convert.md#tryconvertxmltojson)
