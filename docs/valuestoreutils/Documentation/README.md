# ValueStoreUtils worked examples

- [Configuration](Configuration.md) — the two properties: case in keys, and the longest JSON text
- [Core](Core.md) — set, get, remove, count and list raw values
- [Set](Set.md) — typed scalar and JSON setters
- [Get](Get.md) — typed getters with a default on failure
- [TryGet](TryGet.md) — typed getters that report success or failure
- [Helpers](Helpers.md) — empty checks, add-if-missing, take a value out, merge, wildcard search
- [Path](Path.md) — dot-notation access into nested structures
- [Json](Json.md) — whole-store serialization and loading

All examples assume a `ValueStoreUtils` instance named `store`, as it would appear dropped onto a Pega Robot Studio automation's
design surface (or instantiated directly: `var store = new ValueStoreUtils();`).
