# Convert

[Find a method](../../../CrossReference.md#jsonutils-convert) · [Exact signatures](../README.md#convert) · [All pages](README.md)

Convert between JSON text and XML text.

**For every method on this page**

- Every method returns `true` or `false`, sets `message` when it returns `false`, and never throws.
- Inputs are bounded by `MaximumInputCharacters` (default 10,000,000) and outputs by `MaximumOutputCharacters` (default 50,000,000). See [Limits](../README.md#limits).

**On this page:** [TryConvertJsonToXml](#tryconvertjsontoxml) · [TryConvertXmlToJson](#tryconvertxmltojson)

## TryConvertJsonToXml

Converts JSON text to XML text wrapped in an explicit root element.

**In:** json, rootElementName

**Out:** xml

**Example.** Convert an order JSON object into XML wrapped in an `<order>` root element.

```csharp
json.TryConvertJsonToXml("{\"status\":\"closed\",\"priority\":1}", "order", out string xml, out string message);
// xml == "<order><status>closed</status><priority>1</priority></order>"
```

**Limits**

- **`rootElementName` is always required explicitly.** Newtonsoft's underlying converter can sometimes infer a root from JSON shaped as a single top-level property, but this component always requires the name explicitly for predictability.
- **Refuses `!DOCTYPE`, repeated property names, more than 1,000 attributes, and empty JSON.** Returns `false` for:
  - a `!DOCTYPE` property (which a later XML reader could follow)
  - an object that has the same property name more than once (unlike other methods in this component where the last one wins; use an array for repeated elements, such as `{"item":[1,2]}`)
  - an object with more than 1,000 attributes (property names that start with `@`)
  - JSON with no content (empty text, or only spaces and comments)
- **The JSON data decides the XML.** `TryConvertJsonToXml` writes processing instructions (`?name`) and namespaces (`@xmlns`) from the JSON data. They are part of the round trip with [`TryConvertXmlToJson`](#tryconvertxmltojson).
- Bounded by `MaximumInputCharacters` (default 10,000,000), 64 nesting levels, and `MaximumOutputCharacters` (default 50,000,000).

## TryConvertXmlToJson

Converts XML text to JSON text.

**In:** xml

**Out:** json

**Example.** Convert an XML order document into JSON text.

```csharp
json.TryConvertXmlToJson("<order><status>closed</status><priority>1</priority></order>", out string convertedJson, out string message);
// convertedJson == "{\"order\":{\"status\":\"closed\",\"priority\":\"1\"}}"
```

**Limits**

- **Security: rejects any XML containing a DOCTYPE declaration (DTD), returning `false` with a message.** This component has no legitimate need to support DTDs for JSON-conversion input, and parsing untrusted XML with DTDs enabled is a known XXE/entity-expansion security risk.
- **XML comments are left out**, so the JSON has no comments, and converting the JSON back to XML does not bring them back. The text before and after a comment inside an element stays two texts: `<a>1<!--c-->2</a>` gives `{"a":{"#text":["1","2"]}}`.
- **The result is capped to what this component can read again.** Returns `false` when the XML is nested deeper than 64 elements, or when the converted JSON would be nested deeper than 64 levels (repeated XML elements become a JSON array, which is a level too) or longer than `MaximumInputCharacters` (default 10,000,000), as well as `MaximumOutputCharacters` (default 50,000,000).
- Input XML length is bounded by `MaximumInputCharacters` (default 10,000,000).
