# Compare

[Find a method](../../../CrossReference.md#jsonutils-compare) · [Exact signatures](../README.md#compare) · [All pages](README.md)

Compare two JSON documents and list every path where they differ.

> [!WARNING]
> **`true` from `TryDiffJson` means "the comparison completed," not "the documents are equal."** Always check the separate `areEqual` output to know whether the two documents match.

**On this page:** [TryDiffJson](#trydiffjson)

## TryDiffJson

Compares two JSON documents and reports whether they are equal and every path where they differ.

**In:** json1, json2, delimiter

**Out:** areEqual, differingPaths

**Example.** Diff two JSON documents and inspect `areEqual` and `differingPaths`, and handle a `false` return when an input is malformed or exceeds a limit.

```csharp
json.TryDiffJson("{\"status\":\"open\",\"priority\":1}", "{\"status\":\"closed\",\"priority\":1}", ",", out bool areEqual, out string differingPaths, out string message);
// true, areEqual == false, differingPaths == "status"

json.TryDiffJson("{not json", "{\"a\":1}", ",", out areEqual, out differingPaths, out message);
// false - message describes the failure; areEqual and differingPaths are not meaningful
```

**Limits**

- **`true` means the comparison completed, not that the documents are equal.** Unlike every other method in this component, a `true` return does not mean the two documents matched — check the separate `areEqual` output for that.
- **Returns `false` on malformed JSON or above a limit.** It returns `false` (leaving `areEqual` and `differingPaths` not meaningful) when either input is malformed JSON, or when a limit is exceeded: `MaximumInputCharacters` (checked separately on `json1` and `json2`; default 10,000,000), 64 nesting levels, `MaximumResultCount` (default 100,000 differing paths), or `MaximumOutputCharacters` (default 50,000,000).
- **Path ordering is a deterministic pre-order walk of `json1`'s structure, not alphabetical:** keys and indices are visited in `json1`'s own order, with any keys or indices that exist only in `json2` appended after. A whole-document-level difference (such as mismatched root types) is reported as `"$"`.
- **The delimiter is not escaped.** When a differing path contains `delimiter` (for example, a property name containing a comma), the joined list is ambiguous. Choose a delimiter that is not in the property names.
