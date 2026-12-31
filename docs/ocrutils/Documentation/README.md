# OcrUtils Documentation

[Find a method](../../../CrossReference.md#ocrutils) · [Exact signatures](../README.md#methods)

An example for every method on the `OcrUtils` component, with its limits. The pages have the same groups as the
source code and the [README](../README.md).

- [Plain Text](PlainText.md) — region/image to a single recognized string, the size limits, and what happens on a locked computer
- [Structured Results](StructuredResults.md) — positioned lines/words, and finding text on screen
- [Language](Language.md) — checking installed OCR language packs
- [Wait for Text](WaitForText.md) — polling a region until expected text appears

All examples assume an `OcrUtils` instance named `ocr`, as it would appear
dropped onto a Pega Robot Studio automation's design surface (or instantiated
directly: `var ocr = new OcrUtils();`). `mouse` is a `MouseUtils`, `windowUtils` is a
`WindowUtils`, and `Logger` stands for your own log.
