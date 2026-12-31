# Merge

[Find a method](../../../CrossReference.md#jsonutils-merge) · [Exact signatures](../README.md#merge) · [All pages](README.md)

Combine two JSON objects so override values layer onto a base document.

**On this page:** [TryMergeJson](#trymergejson)

## TryMergeJson

Merges two JSON objects, with the second document's values winning on scalar conflicts.

**In:** baseJson, overrideJson

**Out:** mergedJson

**Example.** Layer a partial update onto a base document (keys present only in the base document are kept as-is), and see how arrays, nested objects, and explicit `null` values behave on conflict.

```csharp
json.TryMergeJson("{\"status\":\"open\",\"priority\":1}", "{\"status\":\"closed\"}", out string mergedJson, out string message);
// mergedJson == "{\"status\":\"closed\",\"priority\":1}"

json.TryMergeJson("{\"items\":[1,2]}", "{\"items\":[3]}", out string mergedItems, out message);
// mergedItems == "{\"items\":[1,2,3]}" - concatenated, NOT replaced or merged by index

json.TryMergeJson("{\"address\":{\"city\":\"A\",\"zip\":\"1\"}}", "{\"address\":{\"city\":\"B\"}}", out string mergedNested, out message);
// mergedNested == "{\"address\":{\"city\":\"B\",\"zip\":\"1\"}}" - merged recursively, not replaced wholesale

json.TryMergeJson("{\"note\":\"original\"}", "{\"note\":null}", out string mergedNull, out message);
// mergedNull == "{\"note\":\"original\"}" - an explicit null in the second document does NOT clear the first
```

**Limits**

- **Both inputs must be JSON objects at the root.** A bare array or scalar at either root fails (`false` with a descriptive message), since merging only makes sense between two objects' properties.
- **Arrays present in both documents are concatenated** (base's elements followed by override's), not replaced or merged by index: merging `{"items":[1,2]}` with `{"items":[3]}` gives `{"items":[1,2,3]}`, not `[3]`.
- **An explicit JSON `null` in `overrideJson` does not clear `baseJson`'s existing value** for that key (Newtonsoft's default null-merge behavior). Nested objects present in both documents are merged recursively, not replaced wholesale.
- Both `baseJson` and `overrideJson` are checked separately against `MaximumInputCharacters` (default 10,000,000) and 64 nesting levels; `mergedJson` is bounded by `MaximumOutputCharacters` (default 50,000,000).
