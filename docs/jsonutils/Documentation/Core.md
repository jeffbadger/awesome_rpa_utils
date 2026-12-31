# Core

[Find a method](../../../CrossReference.md#jsonutils-core) · [Exact signatures](../README.md#core) · [All pages](README.md)

Deserialize and serialize .NET objects, and read or update a single value at a JSONPath.

> [!WARNING]
> **In `TryDeserializeObject`, the type name chooses the code that runs: never take `typeName` from untrusted runtime or external data.** Always wire a trusted, design-time-authored value.

**For every method on this page**

- Every method returns `true` or `false`, sets `message` when it returns `false`, and never throws.
- JSON inputs must be a single value with finite numbers, nested at most 64 levels, and within `MaximumInputCharacters` (default 10,000,000). See [Limits](../README.md#limits) and [JSONPath syntax](../README.md#jsonpath-syntax).

**On this page:** [TryDeserializeObject](#trydeserializeobject) · [TrySerializeObject](#tryserializeobject) · [TryGetValueFromJson](#trygetvaluefromjson) · [TrySetValueInJson](#trysetvalueinjson)

## TryDeserializeObject

Deserializes a JSON string into an instance of the named .NET type.

**In:** json, typeName

**Out:** result

**Example.** Deserialize updated order JSON into a custom .NET type, passing the type name as a string rather than a generic parameter.

```csharp
string updatedJson = "{\"order\":{\"status\":\"closed\"}}";
json.TryDeserializeObject(updatedJson, typeof(MyOrderType).AssemblyQualifiedName, out object order, out string message);
```

**Limits**

- **Security: `typeName` chooses the code that runs — never take it from data.** `typeName` must come from a trusted, design-time-authored value wired into the automation (the same trust model as any other literal string parameter wired onto a Robot Studio canvas, such as `CommandLineUtils`'s `allowedProgramsCsv` or `RestCodeGenerator`'s plain-string credential parameters), not a general sandbox for arbitrary caller-chosen types. `TryDeserializeObject` instantiates the type you name and populates its properties from `json`. `TypeNameHandling` is explicitly set to `None`, so JSON content itself cannot smuggle in a different type than the one you named.
- **`typeName` is a string, not a generic parameter.** This matches the native `Json` component's `DeserializeObject(string jsonString, string typeString, out object deserializedObject)` shape, since Robot Studio's designer binds parameters and outputs via reflection over closed, concrete types and cannot offer a generic-parameter picker. `typeName` is resolved via `Type.GetType(typeName)`: a simple name only resolves types in `mscorlib` or already-loaded assemblies, so a type defined elsewhere in the same Robot Studio project may need its assembly-qualified name (`Type.AssemblyQualifiedName`).
- **Date-like strings are not guaranteed to stay as written on untyped members.** Unlike `TryGetValueFromJson` and `TryGetValuesFromJson`, `TryDeserializeObject` uses a separate `JsonSerializer` code path without `DateParseHandling.None` set; deserializing into a target type with an `object`, `JToken`, or `dynamic`-typed member can still reformat a date-like string. It is safe for `string`-typed members, which is the common case and the only one this component's tests exercise.
- **JSON without content is refused; JSON `null` succeeds.** Empty text, or text with only spaces and comments, returns `false`. The JSON literal `null` returns `true` with `result == null`.
- **Finite numbers and `float` members.** Non-finite JSON numbers (`1e999999`, and unquoted `NaN` or `Infinity`) are refused. However, a `float` member on the target type can still become infinite from a JSON number that only a `double` can hold (such as `1e300`).
- Bounded by `MaximumInputCharacters` (default 10,000,000) and 64 nesting levels; text after the first JSON value is refused.

## TrySerializeObject

Serializes a .NET object to a JSON string.

**In:** value

**Out:** json

**Example.** Serialize a .NET object back to JSON text for logging or sending to an API.

```csharp
object order = new { Status = "closed", Priority = 1 };
json.TrySerializeObject(order, out string orderJson, out string message);
```

**Limits**

- Bounded by `MaximumOutputCharacters` (default 50,000,000); returns `false` if the serialized JSON would exceed it.
- Keeps the standard `bool` + `out` signature (`out string json, out string message`) rather than the native `Json` component's `SerializeObject` `⚠@default=SingleOutput` annotation, for consistency with every other method in this suite. Robot Studio's designer can still be configured to show only the `json` output if a single-port surface is wanted.

## TryGetValueFromJson

Reads a single value out of a JSON document at a JSONPath.

**In:** json, path

**Out:** value

**Example.** Read a nested item SKU from an order payload.

```csharp
json.TryGetValueFromJson("{\"order\":{\"items\":[{\"sku\":\"ABC\"}]}}", "order.items[0].sku", out string sku, out string message);
// sku == "ABC"
```

**Limits**

- **JSON `null` returns `true` with `value == null`, not `"null"`.** That is the same `value` as a failed call, so check the `bool` return value, `message`, or [`TryGetValueType`](Query.md#trygetvaluetype) when you need to tell a JSON `null` apart from a missing path or error.
- **Objects and arrays return indented JSON text; scalars return invariant-culture text.** A number is the same text in every culture: `1.5`, never `1,5`. If you want to reject objects and arrays instead of getting JSON text, use [`TryGetStringValue`](Get.md#trygetstringvalue).
- **Date-like strings are read back exactly as written.** JSON is parsed with `DateParseHandling.None`, so a value like `"2026-02-20T08:30:00Z"` comes back byte-for-byte identical to the source text instead of being reformatted into a culture-dependent .NET date string.
- **Do not build `path` from data that you do not trust.** A filter inside a filter reads the document again for each element, and the limits do not bound the running time of a JSONPath.
- `path` may be at most 4,096 characters long, and one regular expression match in a JSONPath filter (`=~`) may take at most one second. Input is bounded by `MaximumInputCharacters` (64 nesting levels) and output by `MaximumOutputCharacters`.

## TrySetValueInJson

Updates an existing value in place at a JSONPath.

**In:** json, path, value

**Out:** updatedJson

**Example.** Change an order's status from `"open"` to `"closed"`.

```csharp
json.TrySetValueInJson("{\"order\":{\"status\":\"open\"}}", "order.status", "closed", out string updatedJson, out string message);
// updatedJson == "{\"order\":{\"status\":\"closed\"}}"
```

**Limits**

- **The path must already exist.** `TrySetValueInJson` replaces a value in place; it does not create new object properties or array elements along the way. Use [`TryAppendToJsonArray`](Array.md#tryappendtojsonarray) to add array elements.
- **The new `value` is always set as a JSON string scalar.** It does not accept a JSON fragment for nested objects or arrays (matching the native `Json` component's string-typed `value` parameter), and passing `null` returns `false`.
- **Do not build `path` from data that you do not trust.** A filter inside a filter reads the document again for each element, and the limits do not bound the running time of a JSONPath.
- Both `json` and `value` are checked separately against `MaximumInputCharacters` (default 10,000,000), `updatedJson` is bounded by `MaximumOutputCharacters` (default 50,000,000), nesting is limited to 64 levels, `path` to 4,096 characters, and one regex match (`=~`) to one second.
