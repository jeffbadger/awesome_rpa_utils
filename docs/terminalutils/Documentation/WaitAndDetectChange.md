# Wait and detect a change

[Find a method](../../../CrossReference.md#terminalutils-wait--prompt--text-pattern) · [Exact signatures](../README.md#wait--prompt--text-pattern) · [All pages](README.md)

Wait until a text is on the screen, or until the screen changes.

> [!WARNING]
> **A closed target window ends the robot too, and each poll attaches the robot to the console again.** So a long wait with a short
> `pollIntervalMs` has the most risk. Do not poll more often than you need, and read
> [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it) first.

**For every method on this page**

- `true` means that it happened in time. The methods never throw.
- **`false` has text in `message` for a timeout and for an error.** Only `timedOut` tells them apart, so the `Simple` methods cannot.
- You can call them directly after `StartConsoleProcess`. The first look at the screen waits for the console, until the process is
  5 seconds old.
- What the polls do to a robot with a console of its own: [The robot's own console](StartAndAttach.md#the-robots-own-console).

**On this page:** [WaitForScreenText, WaitForScreenTextSimple](#waitforscreentext-waitforscreentextsimple) · [WaitForScreenChange, WaitForScreenChangeSimple](#waitforscreenchange-waitforscreenchangesimple)

## WaitForScreenText, WaitForScreenTextSimple

- `WaitForScreenText`: Looks at the screen again and again, until it has a text (or matches a regular expression) or the time runs out.
- `WaitForScreenTextSimple`: Does the same, without `timedOut`.

It is for a console what `WaitForFileStable` of FileWatchUtils is for a file: the automation goes on when the program is ready, and not
too early.

**In:** processId, pattern, useRegex, timeoutMs, pollIntervalMs

**Out:** timedOut (only `WaitForScreenText`)

| Result | `timedOut` | `message` | Meaning |
|---|---|---|---|
| `true` | `false` | *(empty)* | The text is on the screen. |
| `false` | `true` | *text* | The time ran out. |
| `false` | `false` | *text* | An error ended the wait, and `message` says why. |

**Example.** The automation waits for the prompt of the shell before it sends the next command.

```csharp
if (!tu.WaitForScreenTextSimple(processId, "C:\\>", useRegex: false, timeoutMs: 15000,
        pollIntervalMs: 250, out string message))
{
    Logger.Error($"No prompt: {message}");
    return;
}

tu.WriteLine(processId, "dir /b", out message);
```

With a regular expression, it waits for one of several results:

```csharp
if (!tu.WaitForScreenText(processId, @"(Success|Error|Failed)", useRegex: true, timeoutMs: 30000,
        pollIntervalMs: 500, out bool timedOut, out string message))
{
    if (timedOut)
        Logger.Warn("None of the results appeared within 30 seconds.");
    else
        Logger.Error($"The wait failed: {message}");
}
```

**Limits**

- `WaitForScreenText`: **`timedOut` says if the time ran out.** `false` with `timedOut` = `false` is an error.
- `WaitForScreenTextSimple`: **It cannot tell a timeout from an error:** `message` has text for both. Use `WaitForScreenText` when you must know.
- **A closed target window ends the robot, and each poll is a risk.** Use a longer `pollIntervalMs` for a long wait. See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- **A text that is on the screen already counts**, such as the prompt from before your last command.
- **The other program controls the text, so keep a regular expression simple.** If the comparison takes too long, the result is `false`
  with `timedOut` = `true`, at most about 1 second after `timeoutMs`. A pattern with a repeat inside a repeat, such as
  `^(a+)+$`, can do that.
- Upper and lower case are different. Without `useRegex`, the text is searched exactly as you give it.
- Only the visible part of the window is searched, not the text that you can scroll back to. A text that goes on in the next row
  is not found as one text.
- Control characters on the screen are replaced before the search: NUL by a space, the others by `U+FFFD`.
- `timeoutMs` = 0 looks once, immediately. `timeoutMs` must be 0 or more, `pollIntervalMs` and `processId` must be above 0, and
  `pattern` cannot be empty. Otherwise the result is `false`, and `timedOut` is `false`.
- No message has the pattern. The message of a wrong regular expression gives the reason and the position.
- **A program without a console:** the first look waits for the console until the process is 5 seconds old. Then the result is `false`.
  If `timeoutMs` ends first, `timedOut` is `true`.
- **A console that stops answering** ends the wait 10 seconds later, also when `timeoutMs` is shorter, and `timedOut` is `false`. See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).
- The visible window can have at most 4,000,000 characters, 32,766 columns and 32,766 rows. Above a limit, the result is `false`.
- A window that changes its size during a look is read again, up to 5 times in all. Then the result is `false`.

## WaitForScreenChange, WaitForScreenChangeSimple

- `WaitForScreenChange`: Remembers the screen at the start of the call, and waits until it is different or the time runs out.
- `WaitForScreenChangeSimple`: Does the same, without `changed` and `timedOut`.

This helps with a menu or a progress screen, when you know that *something* will change but not what the new text will be.

**In:** processId, timeoutMs, pollIntervalMs

**Out:** changed, timedOut (only `WaitForScreenChange`)

| Result | `changed` | `timedOut` | `message` | Meaning |
|---|---|---|---|---|
| `true` | `true` | `false` | *(empty)* | The screen changed. |
| `false` | `false` | `true` | *text* | The time ran out. |
| `false` | `false` | `false` | *text* | An error ended the wait, and `message` says why. |

**Example.** The automation waits at most 10 seconds for the next step of a progress screen.

```csharp
if (!tu.WaitForScreenChange(processId, timeoutMs: 10000, pollIntervalMs: 500,
        out bool changed, out bool timedOut, out string message))
{
    if (timedOut)
        Logger.Warn("The screen did not change within 10 seconds.");
    else
        Logger.Error($"The wait failed: {message}");
}
```

The same without the two outputs:

```csharp
bool different = tu.WaitForScreenChangeSimple(processId, timeoutMs: 10000, pollIntervalMs: 500, out string message);
```

**Limits**

- `WaitForScreenChange`: **`timedOut` says if the time ran out.** `false` with `timedOut` = `false` is an error.
- `WaitForScreenChangeSimple`: **It cannot tell a timeout from an error:** `message` has text for both. Use `WaitForScreenChange` when you must know.
- **A closed target window ends the robot, and each poll is a risk.** Use a longer `pollIntervalMs` for a long wait. See
  [Keep the window open while the automation uses it](StartAndAttach.md#keep-the-window-open-while-the-automation-uses-it).
- **`timeoutMs` = 0 times out immediately**, because no time has passed in which the screen could change.
- A change from before the call is not seen, for example a fast answer to what you typed. When you know the new text, use
  `WaitForScreenText`.
- Only the visible text counts, not a new color or a cursor that moved. A change that is gone again before the next poll is not seen.
- `timeoutMs` must be 0 or more, and `pollIntervalMs` and `processId` must be above 0. Otherwise the result is `false`, and `timedOut`
  is `false`.
- **A program without a console:** the first look waits for the console until the process is 5 seconds old. Then the result is `false`.
  If `timeoutMs` ends first, `timedOut` is `true`. The time for the first look counts toward `timeoutMs`.
- The console can open before the program prints anything, and its first text is then a change. To wait for the prompt, use
  `WaitForScreenText`.
- **A console that stops answering** ends the wait 10 seconds later, also when `timeoutMs` is shorter, and `timedOut` is `false`. See
  [Time limits of a call](StartAndAttach.md#time-limits-of-a-call).
- The visible window can have at most 4,000,000 characters, 32,766 columns and 32,766 rows. Above a limit, the result is `false`.
- A window that changes its size during a look is read again, up to 5 times in all. Then the result is `false`.
