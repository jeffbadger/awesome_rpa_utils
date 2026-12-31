# Properties

[Find a member](../../../CrossReference.md#jsonutils-properties) · [Exact limits table](../README.md#limits) · [All pages](README.md)

Configure the input size, result count, and output size limits enforced by `JsonUtils` methods.

**For every property on this page**

- None of these properties can throw. Setting a new value applies to later method calls and removes no data.
- `0` means the default limit and a negative number means no limit.
- When a method hits a limit, it returns `false` and `message` names the property that was exceeded.

**On this page:** [MaximumInputCharacters, MaximumResultCount, MaximumOutputCharacters](#maximuminputcharacters-maximumresultcount-maximumoutputcharacters)

## MaximumInputCharacters, MaximumResultCount, MaximumOutputCharacters

- `MaximumInputCharacters`: The longest JSON or XML text, in characters, that a method reads (default 10,000,000).
- `MaximumResultCount`: The most matches, paths, differences, or filtered elements that one method returns (default 100,000).
- `MaximumOutputCharacters`: The longest text, in characters, that a method returns (default 50,000,000).

**Example.** An automation processing smaller webhook payloads tightens the three limits before reading untrusted JSON, then resets `MaximumOutputCharacters` back to its default.

```csharp
json.MaximumInputCharacters = 2_000_000;
json.MaximumResultCount = 5_000;
json.MaximumOutputCharacters = 10_000_000;

// Reset a limit to its default (0) or disable it (-1):
json.MaximumOutputCharacters = 0;
```

**Limits**

- `0` means the default and a negative number means no limit. A negative value or a very large number removes the guard against oversized inputs, result lists, or outputs.
- These properties do not bound the running time of a JSONPath expression: a filter inside a filter reads the document again for each element. **Do not build a JSONPath from data that you do not trust.**
- Fixed limits (64 nesting levels, 4,096-character JSONPath, one-second regex timeout, 1,000 XML attributes per object, 1,000-character `message`) cannot be raised with these properties. See [Limits](../README.md#limits).
- `MaximumInputCharacters`: Checked separately on each JSON or XML document, fragment, or new value that a method reads. Also caps the result length of [`TryAppendToJsonArray`](Array.md#tryappendtojsonarray) and [`TryConvertXmlToJson`](Convert.md#tryconvertxmltojson) so this component can read its own output again. Default: 10,000,000.
- `MaximumResultCount`: Applies to [`TryGetValuesFromJson`](Query.md#trygetvaluesfromjson), [`TryFindPathsByName`](Query.md#tryfindpathsbyname), [`TryDiffJson`](Compare.md#trydiffjson), and [`TryFilterJsonArrayByField`](Array.md#tryfilterjsonarraybyfield). Default: 100,000.
- `MaximumOutputCharacters`: Applies to the text that a method returns. Default: 50,000,000.
