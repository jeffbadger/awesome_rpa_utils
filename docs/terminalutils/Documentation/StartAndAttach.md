# Start and attach

[Find a method](../../../CrossReference.md#terminalutils-attach-lifecycle) · [Exact signatures](../README.md#attach-lifecycle) · [All pages](README.md)

Start a console program, or check if you can use the console of a program that runs already.

> [!WARNING]
> **A closed target window ends the robot too.** Read
> [Keep the window open while the automation uses it](#keep-the-window-open-while-the-automation-uses-it) first.

**For every method on this page**

- When the result is `false`, `message` says why. The methods never throw.
- `IsConsoleAttachable` also has text in `message` when the result is `true` and the answer is "no".

**On this page:** [IsConsoleAttachable](#isconsoleattachable) · [StartConsoleProcess](#startconsoleprocess) · [Keep the window open](#keep-the-window-open-while-the-automation-uses-it) · [The robot's own console](#the-robots-own-console) · [Time limits of a call](#time-limits-of-a-call)

## IsConsoleAttachable

Checks if the other methods can use the console of a process. It really attaches to the console for a moment, and detaches again.

**In:** processId

**Out:** attachable

| Result | `attachable` | `message` | Meaning |
|---|---|---|---|
| `true` | `true` | *(empty)* | You can use this console. |
| `true` | `false` | *text* | The check ran, and the answer is no. `message` says why, for example that the process has no console or has ended. |
| `false` | `false` | *text* | The check gave no answer. `message` says why. |

You can use the console of each process by its ID, not only of the ones that `StartConsoleProcess` started. This helps when
something else started the program: another automation, a scheduled task or a person.

**Example.** Another automation started the program, and this one gets its process ID.

```csharp
if (!tu.IsConsoleAttachable(processId, out bool attachable, out string message))
    Logger.Error($"The check gave no answer: {message}");
else if (!attachable)
    Logger.Warn($"This console cannot be used: {message}");
```

**Limits**

- **`true` means only that the check ran.** The answer is in `attachable`.
- `false` means that there is no answer: `processId` is not above 0, the console did not react in 10 seconds, or another call
  still uses a console.
- **It checks once and does not wait for a program that is starting.** Directly after `StartConsoleProcess`, the answer can be
  "no" for a program that gets its console a moment later.
- **Check an ID from somewhere else shortly before you use it.** Windows gives the ID of an ended process to a new one, and the
  component cannot know if the ID still belongs to the program that you mean.
- **A closed target window ends the robot**, also during this check. See
  [Keep the window open while the automation uses it](#keep-the-window-open-while-the-automation-uses-it).
- The check is a real attach. A robot that is alone in its own console loses that console, also when the attach fails. See
  [The robot's own console](#the-robots-own-console).
- When the console does not answer, later calls fail too. See [Time limits of a call](#time-limits-of-a-call).

## StartConsoleProcess

Starts a program in a console window of its own, so that the other methods can use it. It gets its own window also when the
robot runs in a console, or uses the console of another program at that moment.

**In:** fileName, arguments, workingDirectory

**Out:** processId

`arguments` can be empty or `null`. When `workingDirectory` is empty or `null`, the program gets the current folder of the robot.

**Example.** The automation starts an old report tool, and waits for its prompt before it types.

```csharp
if (!tu.StartConsoleProcess(@"C:\LegacyTools\legacy-report-tool.exe", "--interactive", null,
        out int processId, out string message))
{
    Logger.Error($"The report tool did not start: {message}");
    return;
}

if (!tu.WaitForScreenTextSimple(processId, "Ready>", useRegex: false, timeoutMs: 15000,
        pollIntervalMs: 500, out message))
{
    Logger.Error($"The report tool shows no prompt: {message}");
    return;
}
```

**Limits**

- **Give the full path.** A name without a path is looked up in the folder of the robot program, in its current folder, in the
  Windows folders and then in `PATH`. Anyone who can put a file there can have it started.
- **It returns before the console is ready.** The first read, write or wait tries again until the process is 5 seconds old. If the
  process still has no console then, that call returns `false`. See [Time limits of a call](#time-limits-of-a-call).
- **The console can be there before the program prints anything.** Use
  [`WaitForScreenText`](WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple) to wait for its prompt before you read or type.
- **For a `.bat` or `.cmd` file, some `arguments` are refused:** the result is `false` when they have one of the characters
  `& | < > ^ %` or a line break, also inside quotes. Windows starts such a file through `cmd.exe`, which could run another
  command. Pass such text in an environment variable or a file. **This does not make a value from outside safe:** when the batch
  file uses it as `%VAR%`, `cmd.exe` reads `&` and `|` in it as commands again. Do not use text from outside with `%VAR%` in a
  batch file.
- **A path that names a pipe is refused**, as `fileName` and as `workingDirectory`. A path such as `\\.\pipe\name` or
  `\\server\pipe\name` is not a file or a folder but a pipe of another program, and Windows can connect to that program as
  soon as something asks if the file exists.
- When the result is `false`, `processId` is 0: do not go on with it. An empty `fileName`, and a NUL character in one of the
  three inputs, give `false`.
- The message of a failed start has the name of the file, never the arguments.
- **The ID stays reserved for this process** until the component is disposed. When the process has ended, the other methods do not
  reach another program with the same ID: they return `false`, and `IsConsoleAttachable` says "no". This is so for the last 1,000
  processes that the component started.

## Keep the window open while the automation uses it

During each call that uses a console, the whole robot process belongs to the console of the target for some milliseconds, or longer
when the console is slow. If somebody closes the window at that moment, **Windows ends every process of the console, so also the
robot**. No code inside the robot can prevent it. This is an accepted limit of the component, and no fix is planned.

- Tell users not to close the window while the automation runs.
- The wait methods attach again for each poll. A long wait with a short `pollIntervalMs` has the most risk, so use a longer
  `pollIntervalMs`.
- Ctrl+C and Ctrl+Break in the target do not end the robot: see below.

## The robot's own console

Windows attaches the whole robot process to a console, not only one thread. So each call attaches, does its work and detaches again,
and nothing stays attached between two calls. Calls at the same time take turns, also when they come from different `TerminalUtils`
components in the robot.

**What the robot has after a call**

- A robot without a console, such as Robot Studio, has none afterwards.
- A robot that shares a console with another process gets it back.
- **A robot that is alone in its console loses it with the first call:** Windows closes a console that no process uses.
- Redirected input and output (files, pipes) stay as they were.

**Ctrl+C handlers of the robot.** Each attach also removes the Ctrl+C handlers that a console robot has set
(`Console.CancelKeyPress`). To get your handler back, write `Console.CancelKeyPress -= handler;` and then
`Console.CancelKeyPress += handler;` after the last call.

- This works **only when** that handler is the only subscriber of `CancelKeyPress`, and the robot has no
  `PosixSignalRegistration` (a .NET generic host has some).
- Else add a handler of your own again with the Windows function `SetConsoleCtrlHandler`.
- Neither way protects between a call and the new subscription, and a wait method attaches at each poll.

**Ctrl+C and Ctrl+Break in the target do not end the robot.** The component has a handler for them. It works only while a target is
attached and a moment after that: 2 seconds, or 0.1 second when the robot has its own console. In that time, a Ctrl+C in the
robot's own console has no effect either.

## Time limits of a call

**A program that is starting.** After `StartConsoleProcess`, the first read, write or wait can wait for the console until the process is
5 seconds old. If it still has no console, the call returns `false`. A shorter `timeoutMs` of a wait method limits this time.
`IsConsoleAttachable` checks once and does not wait.

**A program without a console.** Unless startup timed out, a failed attach waits up to 150 ms longer to see if the program has
ended. A program that runs and has no console takes the full extra time.

**A console that does not answer**

- A call returns `false` after 10 seconds. This is also so for a wait method with a shorter `timeoutMs`. The 10 seconds include the
  time that the call waits for its turn after another call.
- **Until that console answers or ends, all other calls that use a console return `false` too**, also for other programs.
- If the message of a write method says that the text can still be typed later, look at the screen before you try again.
- A console that stops in the middle of a call can also hold other parts of the robot, because Windows then starts no new
  thread in it.
