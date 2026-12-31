# Validation

[Find a method](../../../CrossReference.md#jsonutils-validation) · [Exact signatures](../README.md#validation) · [All pages](README.md)

Check whether text is well-formed JSON before passing it to later steps.

**On this page:** [IsValidJson](#isvalidjson)

## IsValidJson

Checks whether text is well-formed JSON before doing anything else with it.

**In:** json

**Out:** nothing

**Example.** Guard caller-supplied or externally-sourced text before committing to further processing. Every other method already fails closed on malformed JSON, so `IsValidJson` is useful when an automation needs to branch specifically on validity first.

```csharp
string candidateText = "{\"order\":{\"status\":\"open\"}}";
bool ok = json.IsValidJson(candidateText, out string message);
if (!ok)
{
    // message describes the parse failure, e.g. an unexpected token or an unclosed brace.
}
```

**Limits**

- **Accepts more than standard JSON.** It uses the same parser as the other methods, so single quotes, unquoted property names, comments, trailing commas, and the numbers `010` (8) and `0x10` (16) are all reported as valid.
- **Must be one JSON value.** Text after the first value (`{} x`, or a second JSON document) returns `false`.
- **Numbers must be finite.** `1e999999`, and `NaN` or `Infinity` without quotes, return `false`. In quotes (`"NaN"`, `"Infinity"`) they are normal text and are accepted.
- Bounded by `MaximumInputCharacters` (default 10,000,000) and 64 nesting levels.
