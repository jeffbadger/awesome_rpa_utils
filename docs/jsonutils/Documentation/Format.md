# Format

[Find a method](../../../CrossReference.md#jsonutils-format) · [Exact signatures](../README.md#format) · [All pages](README.md)

Reformat JSON whitespace for readability or compact storage without changing the document's content.

**On this page:** [TryPrettyPrintJson, TryMinifyJson](#tryprettyprintjson-tryminifyjson)

## TryPrettyPrintJson, TryMinifyJson

- `TryPrettyPrintJson`: Reformats JSON with indentation for a log or a review screen.
- `TryMinifyJson`: Reformats JSON with all insignificant whitespace removed before storing or transmitting it.

**In:** json

**Out:** formattedJson (`TryPrettyPrintJson`), minifiedJson (`TryMinifyJson`)

**Example.** Pretty-print a compact JSON object for display, then minify it back into a single line.

```csharp
json.TryPrettyPrintJson("{\"status\":\"open\",\"priority\":1}", out string formattedJson, out string message);
// formattedJson ==
// {
//   "status": "open",
//   "priority": 1
// }

json.TryMinifyJson(formattedJson, out string minifiedJson, out message);
// minifiedJson == "{\"status\":\"open\",\"priority\":1}"
```

**Limits**

- Both methods only reformat whitespace — they do not reorder properties, change value types, or otherwise alter the document's content.
- `TryPrettyPrintJson`: Adding indentation makes the output longer than the input and returns `false` if the result would exceed `MaximumOutputCharacters` (default 50,000,000).
- Both methods are bounded by `MaximumInputCharacters` (default 10,000,000), `MaximumOutputCharacters` (default 50,000,000), and 64 nesting levels.
