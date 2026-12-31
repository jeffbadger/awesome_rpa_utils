# Visual

[Find a method](../../../CrossReference.md#uiautomationutils) · [Exact signatures](../README.md) · [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages) · [All pages](README.md)

All three forms draw the outline in screen coordinates.

**On this page:** [HighlightElement](#highlightelement)

## HighlightElement

Flashes an inverting rectangle around an element to visually confirm which on-screen element it corresponds to.<br>
**In:** element [flashes = 3] [flashMs = 200] [lineWidth = 3] [colorRef = 0x0000FF]<br>**or** element, red, green, blue [flashes = 3] [flashMs = 200] [lineWidth = 3]<br>**or** element, color [flashes = 3] [flashMs = 200] [lineWidth = 3]<br>
**Out:** success and `message`

**Example.**

```csharp
if (uia.FindByAutomationId(window, "SubmitButton", out AutomationElement element, out _))
{
    uia.HighlightElement(element, out _);
}
```

`HighlightElement` also has an RGB-component overload and a
`System.Drawing.Color` overload for designers with a color proxy. The packed `colorRef` uses `0xBBGGRR`. Each RGB component ranges from 0 to 255:

```csharp
uia.HighlightElement(element, red: 0, green: 255, blue: 0, out _);       // RGB components
uia.HighlightElement(element, System.Drawing.Color.Lime, out _);        // named/system color
```

**Limits**

- All three overloads treat values below 1 for `flashes`, `flashMs` and `lineWidth` as 1.
Each flash lasts `flashMs` milliseconds, with an equal pause between flashes.
If `(2 × flashes − 1) × flashMs` exceeds 60,000 milliseconds (60 seconds) or
`lineWidth` exceeds 100 pixels, the call returns `false` with a message before reading the element.
For example, two 20-second flashes with a 20-second pause pass the input check, but drawing time alone
can shorten the last flash and cause the method to return `false`. Leave some time to spare.
Windows can extend short sleeps. If the flashing loop runs out of its 60 seconds, it erases the rectangle
and returns `false` with a message if any flash was shortened or omitted. Scheduling and cleanup can delay the return.

- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)
