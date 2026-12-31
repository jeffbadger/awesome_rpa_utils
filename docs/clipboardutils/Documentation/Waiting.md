# Waiting for the clipboard

An automation that copies from another application has to know when the copy has *happened*.
A fixed sleep is either too short (the copy has not finished) or wastes time. The clipboard keeps
a **sequence number** that changes every time its contents change, so waiting is exact. This page
also lists the formats on the clipboard and asks whether one of them is there.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, there was an error and `message` says what.
- A wait that runs out is a normal outcome, not an error: it returns `false` with `timedOut` set and no `message`.
- After `Dispose` every method returns `false` with "The component has been disposed.". Disposing
  the component also ends a wait on another thread at once: `false`, `timedOut` `false`, with a message.

**On this page:** [GetClipboardSequenceNumber](#getclipboardsequencenumber) · [GetFormatsJson](#getformatsjson) · [IsFormatAvailable](#isformatavailable) · [WaitForClipboardChange](#waitforclipboardchange) · [WaitForClipboardChangeSince](#waitforclipboardchangesince) · [WaitForClipboardFormat](#waitforclipboardformat) · [Timeouts, and what changed means](#timeouts-and-what-changed-means)

## GetClipboardSequenceNumber

Reads the clipboard's sequence number, which changes whenever its contents change.

**In:** nothing

**Out:** sequenceNumber

**Example.** The automation notes the number before a step that changes the clipboard, so a later wait cannot miss a fast copy:

```csharp
clipboard.GetClipboardSequenceNumber(out long before, out _);
keyboard.PressKeyWithModifiers(VirtualKey.C, ModifierKeys.Control, out _);
clipboard.WaitForClipboardChangeSince(before, 5000, 50, out _, out _);
```

The wait reads the sequence number, not the content: it cannot tell a copy that you care about
from any other change. Read the number directly **before** the step that causes the copy, and wait
with [`WaitForClipboardChangeSince`](#waitforclipboardchangesince). For the numbers that a wait
accepts, and what a timeout means: [Timeouts, and what changed means](#timeouts-and-what-changed-means).

## GetFormatsJson

Lists the formats on the clipboard, in the order the owner offered them, as JSON. Listing them does not ask the clipboard's owner to produce any data.

**In:** nothing

**Out:** formatsJson

**Example.** After a copy, the automation records what kinds of content came in:

```csharp
clipboard.GetFormatsJson(out string json, out _);
// [{"id":13,"name":"CF_UNICODETEXT","registered":false},{"id":49370,"name":"HTML Format","registered":true}]
```

**Limits**

- An empty clipboard is a success with `[]`.
- The format names come from the program that copied. In a `message`, their control characters are
  written as `\u000A` and a name is cut at 80 characters; the JSON has the whole name.
- It lists what is there: it does not render any data, so a lazy copy (an application that produces
  its data only when it is asked) is not made to produce anything.

## IsFormatAvailable

Whether a format is on the clipboard. It names a format by its `CF_` name (with or without the prefix, any case), by a number (`15` or `0x0F`), or by the name it was registered under.

**In:** formatName

**Out:** available

**Example.** The automation checks once, before it starts to wait for a file list:

```csharp
clipboard.IsFormatAvailable("CF_HDROP", out bool files, out string message);
```

**Limits**

- `false` from the method means that the question could not be answered - the name is empty or
  not a valid format name - and `message` says so. Whether the format is there is then in
  `available`, which is `false` either way: look at the result of the method first.
- A name that was never used is a valid name, with `available` = `false`: asking does not register
  the name with Windows, so you can ask for any name.

## WaitForClipboardChange

Waits for the clipboard to change, measured from the moment of the call.

**In:** timeoutMs, pollIntervalMs

**Out:** timedOut

**Example.** Nothing of this automation can change the clipboard before the call; it waits for the first copy to appear:

```csharp
if (!clipboard.WaitForClipboardChange(30000, 50, out bool timedOut, out string message))
{
    if (timedOut) /* nothing was copied in 30 seconds */;
    else          Logger.Error(message);   // the call could not run
}
```

**Limits**

- `false` with `timedOut` = `true` and no `message` means that the time ran out. That is normal:
  nothing changed within `timeoutMs`. `false` with a message and `timedOut` = `false` is a problem
  with the call. More: [Timeouts, and what changed means](#timeouts-and-what-changed-means).
- It measures from the call. When the change may happen before the wait begins - for example when
  the step that causes it comes just before - read
  [`GetClipboardSequenceNumber`](#getclipboardsequencenumber) first and use
  [`WaitForClipboardChangeSince`](#waitforclipboardchangesince) instead.
- Any change counts, also one of your own steps. It cannot tell a copy that you care about from any
  other change: it reads the sequence number, not the content.

## WaitForClipboardChangeSince

Waits until the sequence number is no longer the one you give, so a change made before the wait began is not missed. It returns at once if the clipboard has already changed since that number was read.

**In:** sequenceNumber, timeoutMs, pollIntervalMs

**Out:** timedOut

**Example.** Press Ctrl+C in a legacy application, then read what it copied:

```csharp
// 1. Note the number BEFORE the step that changes the clipboard.
clipboard.GetClipboardSequenceNumber(out long before, out _);

// 2. The step that causes the copy.
keyboard.PressKeyWithModifiers(VirtualKey.C, ModifierKeys.Control, out _);

// 3. Wait for the number to move.
if (clipboard.WaitForClipboardChangeSince(before, 5000, 50, out bool timedOut, out string message))
{
    clipboard.GetClipboardText(out string copied, out _, out _);
}
else if (timedOut)
{
    // nothing was copied within 5 seconds (nothing selected? focus in the wrong place?)
}
else
{
    Logger.Error(message);   // an invalid argument, not a timeout
}
```

**Limits**

- `false` with `timedOut` = `true` and no `message` means that the time ran out; `false` with a
  message and `timedOut` = `false` is a problem with the call. More:
  [Timeouts, and what changed means](#timeouts-and-what-changed-means).
- Read the number with [`GetClipboardSequenceNumber`](#getclipboardsequencenumber) directly before
  the step: a fast application that copies before the wait begins is then not missed. The wait
  itself reads the number, not the content.
- `sequenceNumber` must be a value from `GetClipboardSequenceNumber` (0 to 4,294,967,295);
  anything else is refused.

## WaitForClipboardFormat

Waits until a format is on the clipboard. It checks first, so it returns at once when the format is already there.

**In:** formatName, timeoutMs, pollIntervalMs

**Out:** timedOut

**Example.** The automation waits for a file list, however the user or another process copied it:

```csharp
clipboard.WaitForClipboardFormat("CF_HDROP", 30000, 100, out bool timedOut, out _);

clipboard.WaitForClipboardFormat("HTML Format", 10000, 50, out timedOut, out _);   // a registered name
clipboard.WaitForClipboardFormat("DIB", 10000, 50, out timedOut, out _);           // an image
```

**Limits**

- `false` with `timedOut` = `true` and no `message` means that the time ran out; `false` with a
  message and `timedOut` = `false` is a problem with the call (a name that is empty or not a valid
  format name, for example). More: [Timeouts, and what changed means](#timeouts-and-what-changed-means).
- A format is named as in [`IsFormatAvailable`](#isformatavailable), and waiting for a name that
  was never used does not register it with Windows.
- To ask the same question once, without waiting, use `IsFormatAvailable`; to list everything on
  the clipboard, use `GetFormatsJson`.

## Timeouts, and what changed means

- `timeoutMs` is 0 to 3,600,000 (an hour); 0 checks once. `pollIntervalMs` is 5 to 60,000 (50 is a
  typical polling pace). Anything else is refused with a message; that is a `false` with `timedOut`,
  `false`.
- The sequence number changes on *any* change, including ones your own steps make, so measure from a
  number read just before the step you care about.
- Polling the sequence number needs no open clipboard, so waiting never interferes with the application
  that is copying.
- On a thread with a user interface (STA), a wait lets some Windows messages through, so an event handler can run during it.
- Disposing the component ends a wait on another thread at once: `false`, `timedOut` `false`, and a message.
