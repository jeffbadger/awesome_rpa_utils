# ScreenCaptureUtils Documentation

Real-world usage examples and the limits of every method on the `ScreenCaptureUtils`
component, organized by the same categories used in the source code and the
top-level [README](../README.md). To find a method by what it does, start at the
[cross-reference](../../../CrossReference.md#screencaptureutils).

- [Properties](Properties.md) — keeping copied pictures out of the clipboard history
- [Core Capture](CoreCapture.md) — screen/region/window/clipboard capture and evidence trails
- [Verification & Comparison](VerificationAndComparison.md) — hashing, change-detection, and baseline diffing
- [Annotation & Redaction](AnnotationAndRedaction.md) — highlighting, arrows, and PII redaction on saved screenshots

All examples assume a `ScreenCaptureUtils` instance named `screenCapture`, as
it would appear dropped onto a Pega Robot Studio automation's design surface
(or instantiated directly: `var screenCapture = new ScreenCaptureUtils();`).

**Coordinate spaces differ by category** — Core Capture and Verification &
Comparison methods take absolute screen pixels; Annotation & Redaction
methods take pixels local to the saved image file. See
[Converting screen coordinates to image coordinates](AnnotationAndRedaction.md#converting-screen-coordinates-to-image-coordinates)
when you need to annotate the exact spot a screen capture just wrote.
