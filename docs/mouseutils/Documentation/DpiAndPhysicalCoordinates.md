# DPI & Physical Coordinates

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#dpi--physical-coordinates) · [All pages](README.md)

Work correctly on monitors with a high DPI, where the coordinates of a program can be scaled and
are not the real pixels of the screen.

**On this page:** [GetPhysicalCursorX, GetPhysicalCursorY](#getphysicalcursorx-getphysicalcursory) · [IsProcessDpiAware](#isprocessdpiaware)

## GetPhysicalCursorX, GetPhysicalCursorY

- `GetPhysicalCursorX`: Gets the cursor X in physical pixels (unaffected by DPI scaling).<br>
  **In:** nothing<br>
  **Out:** x
- `GetPhysicalCursorY`: Gets the cursor Y in physical pixels (unaffected by DPI scaling).<br>
  **In:** nothing<br>
  **Out:** y

The result is `true` or `false`. When it is `false`, `message` says why. The example skips `message` with `out _`.

**Example.** The automation runs on a 200%-scaled 4K monitor, but the process
hosting it is DPI-unaware. `GetX()`/`GetY()` report virtualized (scaled)
coordinates, which don't match the physical pixel positions a screenshot tool
reports. The automation uses the physical variants to correlate with a
screenshot-based OCR result.

```csharp
mouse.GetPhysicalCursorX(out int physicalX, out _);
mouse.GetPhysicalCursorY(out int physicalY, out _);
CorrelateWithScreenshotCoordinates(physicalX, physicalY);
```

## IsProcessDpiAware

Returns `true` if the process is DPI-aware (any level); `false` if DPI-unaware.

**In:** nothing<br>
**Out:** returns `true` when DPI-aware, **no message**

**Example.** A support engineer is diagnosing "clicks land in the wrong place
on this laptop" reports. The automation logs its DPI-awareness state at
startup so the engineer can immediately tell whether the classic DPI-virtualization
bug is in play before digging further.

```csharp
if (!mouse.IsProcessDpiAware())
{
    Logger.Warn("Process is DPI-unaware — MoveTo/ClickAt use virtualized " +
                "coordinates and may be off on scaled monitors. " +
                "Consider marking the app manifest as DPI-aware.");
}
```
