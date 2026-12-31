# Properties

[Find a method](../../../CrossReference.md#clipboardutils) · [Exact types](../README.md#properties) · [All pages](README.md)

How much clipboard data the component will copy into the robot's memory, and keep.

**On this page:** [MaximumClipboardMegabytes](#maximumclipboardmegabytes)

After `Dispose` the property keeps its value, but the methods of the component no longer run: they return `false` with "The component has been disposed.". The property itself still gives the number it was set to.

## MaximumClipboardMegabytes

The most clipboard data, in megabytes, that one read will copy into the robot's memory and that all saved snapshots together will hold, the names of the formats included: 1 to 1,024, and 128 when you do not set it. A clipboard bigger than this is refused, never partly copied.

**Example.** A step reads big copied images. The number comes from a settings file, so it may be wrong:

```csharp
var clipboard = new ClipboardUtils();   // in the designer, drag this component onto the surface
int limitFromSettings = ReadLimit();    // may be anything
if (limitFromSettings >= 1 && limitFromSettings <= 1024)
    clipboard.MaximumClipboardMegabytes = limitFromSettings;
```

**Limits**

- `MaximumClipboardMegabytes`: **Setting it can throw.** A number below 1 or over 1,024 throws `ArgumentOutOfRangeException`, and that stops the automation. **No method of the component sets it and returns `false` instead** (other components have such a method: this one does not). Set it in the designer, and check a number that comes from data before you assign it.
- It is not one total. It limits a read, all held snapshots together, and all history items together, each on its own; the names of the formats count too.
- Lowering it removes nothing: snapshots that are already held stay, and the history keeps its items. The lower limit applies to the next read, save and copied item, and one that would go over it is refused.
- It does not bound what Windows copies first: to read a format, Windows copies the whole block into the robot's process before its size is known. Only then is the limit checked, and a block over it is refused. So a program that copies something very big can make the robot use that much memory for a moment. No call of Windows gives the size first, so no setting can prevent it. The reads it applies to: text, file lists, snapshots, pastes and the history (see [GetClipboardText](Paste.md#getclipboardtext), [GetFileDropListJson](FileLists.md#getfiledroplistjson-getfiledroplisttext), [SaveClipboard](Snapshots.md#saveclipboard) and [StartClipboardHistory](History.md#startclipboardhistory)).
- The names of the formats count towards the limit of snapshots and history items, but a single item's `bytes` field is the data only.
