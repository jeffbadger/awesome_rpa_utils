# Write input

[Find a method](../../../CrossReference.md#terminalutils-write--console-input) · [Exact signatures](../README.md#write--console-input) · [All pages](README.md)

Type text into a console program. The window can be minimized or behind other windows.

> [!WARNING]
> - **Text from outside can submit a line.** Use [`WriteTextWithoutControls`](#writetextwithoutcontrols) for each value that the
>   automation did not make itself.
> - **All programs of the console read the same input**, and each of them can read what you type, also a password.
> - **A closed target window ends the robot too.** Read
>   [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it) first.

**For every method on this page**

- **`true` means that the keys were sent**, not that a command ran.
- **`false` does not always mean that nothing was typed.** `message` says it: see [When it returns false](#when-it-returns-false).
  The methods never throw.
- The text goes directly into the input of the console. This is different from `KeyboardUtils`: the window needs no focus, and it does
  not have to be visible.
- A program that is busy shows the text later, when it reads its input again. That is normal.
- What a call does to a robot with a console of its own: [The robot's own console](StartAndAttach.md#the-robots-own-console).

**On this page:** [WriteText](#writetext) · [WriteTextWithoutControls](#writetextwithoutcontrols) · [WriteLine](#writeline) · [What each control character does](#what-each-control-character-does) · [When it returns false](#when-it-returns-false)

## WriteText

Types a text, and does not press Enter after it.

**In:** processId, text

**Out:** nothing else

**Example.** The automation types the start of a file name, and Tab completes it.

```csharp
if (!tu.WriteText(processId, "type partial-file-nam\t", out string message))
    Logger.Error($"Typing failed: {message}");
```

**Limits**

- **A control character in the text is typed too.** A carriage return submits the line in `cmd.exe` and in PowerShell, and what comes
  after it runs as the next command. An Esc clears what your automation typed before it. For a value from outside, use
  [`WriteTextWithoutControls`](#writetextwithoutcontrols). To remove only the line breaks is not enough. See
  [What each control character does](#what-each-control-character-does).
- **All programs of the console read the same input.** Each of them can read the text, also a password.
- **After `false`, a part of the text can be typed, or it can still be typed later.** Read `message` and look at the screen before you
  try again. See [When it returns false](#when-it-returns-false).
- One call types at most 100,000 characters. A longer text gives `false`, and nothing is typed. Send it in parts.
- An empty text is a success that types nothing, and the process is not checked. `null`, and a `processId` that is not above 0,
  give `false`.
- **It was not checked with every console program.** It is expected to work with the usual programs that read a line.
- **A closed target window ends the robot.** See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- A call can take some seconds for a program that is starting, or 10 seconds when the console does not answer. The console can be
  there before the program reads: wait for its prompt with
  [`WaitForScreenText`](WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple). See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).

## WriteTextWithoutControls

Types a text as `WriteText` does, but refuses a text with a control character. Use it for each value that the automation did not make
itself.

**In:** processId, text

**Out:** nothing else

**Example.** The name comes from a mail. The automation types it, and then presses Enter.

```csharp
if (tu.WriteTextWithoutControls(processId, customerName, out string message))
    tu.WriteLine(processId, "", out message);
else
    Logger.Error($"The name was not typed: {message}");
```

A value from a file, a mail or a web page can hold a carriage return. `WriteText` types it as Enter: in `cmd.exe` and in PowerShell the
line is submitted, and the rest of the value runs as the next command.

**To remove the line breaks from a value is not enough.** An Esc in it clears the line, also in `cmd.exe`: it removes the command and the
quote that your automation put before the value, and the rest of the value is the new command.

**Limits**

- **It does not make a value safe for a shell.** `&`, `|`, `%` and quotes keep their meaning there: in `cmd.exe`, `a & del x` is still
  two commands. Do not type values from outside into a shell command.
- A text with a control character (`U+0000` to `U+001F`, `U+007F` to `U+009F`: a line break, a tab, Esc, Ctrl+C and others) gives
  `false`, and nothing is typed. The message never has the text.
- **All programs of the console read the same input.** Each of them can read the text, also a password.
- **After another `false`, a part of the text can be typed, or it can still be typed later.** Read `message` and look at the screen
  before you try again. See [When it returns false](#when-it-returns-false).
- One call types at most 100,000 characters. A longer text gives `false`, and nothing is typed. Send it in parts.
- An empty text is a success that types nothing, and the process is not checked. `null`, and a `processId` that is not above 0,
  give `false`.
- It was not checked with every console program, as [`WriteText`](#writetext).
- **A closed target window ends the robot.** See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- A call can take some seconds for a program that is starting, or 10 seconds when the console does not answer. The console can be
  there before the program reads: wait for its prompt with
  [`WaitForScreenText`](WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple). See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).

## WriteLine

Types a text and presses Enter after it, so that a shell submits the line.

**In:** processId, text

**Out:** nothing else

**Example.** The automation sends a command to the shell.

```csharp
if (!tu.WriteLine(processId, "dir /b", out string message))
    Logger.Error($"The command was not sent: {message}");
```

**Limits**

- **It does not check the text.** A carriage return in it submits a line too, and an Esc clears what is before it. For a value from
  outside, use [`WriteTextWithoutControls`](#writetextwithoutcontrols), and then `WriteLine` with an empty text.
- **`true` means that the keys were sent, not that a command ran.** With an open quote or brace, PowerShell goes on to a second line.
- **Send one `WriteLine` for each line.** A text with `\r\n` types a `j` at the start of the next line in PowerShell.
- **All programs of the console read the same input.** Each of them can read the text, also a password.
- **After `false`, a part of the text can be typed, or it can still be typed later.** Read `message` and look at the screen before you
  try again. See [When it returns false](#when-it-returns-false).
- The text can have at most 99,999 characters, because Enter counts too. A longer text gives `false`, and nothing is typed. Send it
  in parts, with `WriteText` for all but the last.
- An empty text and `null` only press Enter. A `processId` that is not above 0 gives `false`.
- It was not checked with every console program, as [`WriteText`](#writetext).
- **A closed target window ends the robot.** See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- A call can take some seconds for a program that is starting, or 10 seconds when the console does not answer. The console can be
  there before the program reads: wait for its prompt with
  [`WaitForScreenText`](WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple). See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).

## What each control character does

A carriage return, a tab, a backspace and Esc are sent as the keys Enter, Tab, Backspace and Esc. No other character is sent with a key
code.

What `WriteText` does with them, measured on Windows 11 with `echo o` + the character + `ne`:

| Character | `cmd.exe` | PowerShell 5.1 with PSReadLine |
|---|---|---|
| Carriage return `\r` | **Submits the line**; the rest is typed on the next one | **Submits the line**; the rest is typed on the next one |
| Line feed `\n` | Nothing to see | Types `j` |
| Tab `\t` | Completes a file name, if one matches | Completes a word or a file name, if one matches |
| Esc `\u001B` | Clears the line | Clears the line |
| Backspace `\b` | Deletes the character before it | Deletes the character before it |
| Ctrl+C `\u0003` | Types `^C`; stops nothing | Types `c` |

- Other programs can read each of these characters in their own way.
- **A program that asks for terminal input** (virtual terminal input mode, as `ssh` does) gets what a real keyboard gives there: a
  backspace arrives as `U+007F`.

## When it returns false

| `message` | What happened | What to do |
|---|---|---|
| "Nothing was typed. The text has ... characters" | The text is too long: at most 100,000 characters, for `WriteLine` 99,999, because its Enter counts. | Send the text in parts. |
| "Nothing was typed. The text holds a control character" | Only `WriteTextWithoutControls`: the value can submit a line. | Do not type this value. |
| "Only N of M input events were written" | **The first part of the text is typed.** | Do not simply try again: that would type it twice. Look at the screen. |
| "... it can still be typed later" | **The console did not answer in 10 seconds, but it has the text already.** | Look at the screen before you try again. |

Each other message is an error from before the text was sent, or from Windows, such as a process that has ended or has no console.
