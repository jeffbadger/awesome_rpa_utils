# Read and capture

[Find a method](../../../CrossReference.md#terminalutils-read--screen-buffer) · [Exact signatures](../README.md#read--screen-buffer) · [All pages](README.md)

Read what is on the screen of a console program: the cursor, the rows, or the whole text. The window can be minimized or behind
other windows.

> [!WARNING]
> **A closed target window ends the robot too.** Read
> [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it) first.

**For every method on this page**

- When the result is `false`, `message` says why. The methods never throw.
- **Only the visible part of the window is read**, not the text that you can scroll back to.
- A `processId` that is not above 0 gives `false`.
- Each call attaches the robot to the console of the target. What this does to a robot with a console of its own:
  [The robot's own console](StartAndAttach.md#the-robots-own-console).

**On this page:** [GetCursorPosition](#getcursorposition) · [ReadScreenRowsJson](#readscreenrowsjson) · [CaptureScreenText](#capturescreentext)

## GetCursorPosition

Gives the row and the column of the cursor. Both start at 0, at the top left corner of the visible part of the window. `row` counts as
`RowIndex` of `ReadScreenRowsJson` does.

**In:** processId

**Out:** row, column

**Example.** The automation types only when the cursor is in the input field of the form.

```csharp
if (!tu.GetCursorPosition(processId, out int row, out int column, out string message))
{
    Logger.Error($"The cursor could not be read: {message}");
    return;
}

if (row == 5 && column == 20)
    tu.WriteLine(processId, "4711", out message);
```

**Limits**

- **A closed target window ends the robot.** See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- When somebody scrolled the window away from the cursor, `row` or `column` can be below 0 or larger than the window.
- A call can take some seconds for a program that is starting, or 10 seconds when the console does not answer. See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).

## ReadScreenRowsJson

Gives the visible rows as a JSON array of `{ RowIndex, Text, Fields }`. `Fields` has the parts of `Text`, split where there are 2 or
more spaces.

**In:** processId

**Out:** json

**Example.** The automation reads a table from the screen. `json` can be, for example,
`[{"RowIndex":0,"Text":"4711   Open   12.50","Fields":["4711","Open","12.50"]}]`.

```csharp
if (!tu.ReadScreenRowsJson(processId, out string json, out string message))
    Logger.Error($"The screen could not be read: {message}");
```

**Limits**

- **The JSON has all visible text, also a password or a key that the program shows.** Think before you log it.
- **The split into `Fields` is a guess**, good enough for the usual tables of command-line programs. It is no 3270 or 5250 terminal
  emulation and does not know the real fields of the program: two columns with only one space between them are one field.
- Only the visible part of the window is read, not the text that you can scroll back to.
- Spaces at the end of a row are removed.
- Control characters that the program put on its screen are replaced: NUL by a space, the others by `U+FFFD`.
- **The visible window can have at most 4,000,000 characters, 32,766 columns and 32,766 rows.** Above a limit, the result is `false`,
  and `message` names what is too large: make that smaller. At 32,767 columns Windows can return blank text, and at 32,767 rows
  it can report an overflow.
- A window that changes its size during the read is read again, up to 5 times in all. Then the result is `false`.
- **A closed target window ends the robot.** See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- A call can take some seconds for a program that is starting, or 10 seconds when the console does not answer. See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).

## CaptureScreenText

Gives the visible text of the window, one line for each row. With `preserveAnsi`, the text also has color codes (ANSI).

**In:** processId, preserveAnsi

**Out:** text

**Example.** The automation takes the text to search in it.

```csharp
if (!tu.CaptureScreenText(processId, preserveAnsi: false, out string text, out string message))
    Logger.Error($"The screen could not be read: {message}");
else if (text.Contains("ERROR"))
    Logger.Warn("The program shows an error.");
```

The same with colors, for a log that a person reads in a terminal or in a log viewer that knows color codes:

```csharp
tu.CaptureScreenText(processId, preserveAnsi: true, out string coloredText, out string message);
```

**Limits**

- **The text is all that is visible, also a password or a key that the program shows.** Think before you log it.
- **`preserveAnsi` makes the color codes again. It does not copy the ones of the program.** Windows keeps only the color of each
  character, and the original codes are gone when the screen is read. The result looks the same in a terminal, but it is not
  byte for byte what the program wrote.
- Only the visible part of the window is read, not the text that you can scroll back to.
- Spaces at the end of a row are removed, also when they have a background color.
- Control characters that the program put on its screen are replaced: NUL by a space, the others by `U+FFFD`. So a log cannot run
  the escape sequences of the program when somebody shows it in a terminal. With `preserveAnsi`, only the color codes of the
  component are in the text.
- **The visible window can have at most 4,000,000 characters, 32,766 columns and 32,766 rows.** Above a limit, the result is `false`,
  and `message` names what is too large: make that smaller. At 32,767 columns Windows can return blank text, and at 32,767 rows
  it can report an overflow.
- A window that changes its size during the read is read again, up to 5 times in all. Then the result is `false`.
- **A closed target window ends the robot.** See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- A call can take some seconds for a program that is starting, or 10 seconds when the console does not answer. See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).
