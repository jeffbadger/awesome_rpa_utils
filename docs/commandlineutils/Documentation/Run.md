# Run

[Find a method](../../../CrossReference.md#commandlineutils-run) · [Exact signatures](../README.md#run) · [All pages](README.md)

Run a program or a shell command, wait until it ends, and get its exit code and its output.

> [!WARNING]
> **Never pass text from outside into a shell command.** Use [`Run`](#run-runflat) with an `.exe` when you do not need pipes,
> redirection or shell built-ins. Read the limits of [`RunShellCommand`](#runshellcommand-runshellcommandflat) first.

**For every method on this page**

- **`true` means that the program ran, not that it worked.** Look at `TimedOut` first, then at `ExitCode`.
- `false` means that the program could not be run at all, and `message` says why. The methods never throw, also for a missing
  program.
- **Look at the result of the method before you use its outputs.** With `false`, `result` is `null`, and so are the texts of the
  `Flat` methods.
- `RunFlat` and `RunShellCommandFlat` do the same work as `Run` and `RunShellCommand`, for a designer that cannot make or read the
  objects `CommandResult`, `IDictionary`, `Encoding` and `string[]`. They have single values and text in place of them.

**On this page:** [Run, RunFlat](#run-runflat) · [RunShellCommand, RunShellCommandFlat](#runshellcommand-runshellcommandflat) · [The rules of allowedPrograms](#the-rules-of-allowedprograms) · [Timeouts and processes that stay](#timeouts-and-processes-that-stay) · [Output that is missing or garbled](#output-that-is-missing-or-garbled) · [Environment variables and encoding as text](#environment-variables-and-encoding-as-text)

## Run, RunFlat

- `Run`: Runs a program directly, without a shell, waits until it ends, and gives its exit code and output as one object.
- `RunFlat`: The same, with a separate output for each value.

**In:** fileName [arguments = null] [workingDirectory = null] [timeoutMs = -1], and then

- `Run`: [environmentVariables = null] [outputEncoding = null]
- `RunFlat`: [environmentVariablesText = null] [outputEncodingName = null]

**Out:**

- `Run`: result, with `ExitCode`, `StandardOutput`, `StandardError`, `TimedOut` and `OutputTruncated`
- `RunFlat`: exitCode, standardOutput, standardError, timedOut, outputTruncated

**Example of `Run`.** The automation checks if a computer answers.

```csharp
if (!cmd.Run(@"C:\Windows\System32\ping.exe", out CommandResult result, out string message, "-n 4 127.0.0.1", timeoutMs: 30000))
    Logger.Error($"Could not run ping: {message}");
else if (result.TimedOut)
    Logger.Error("ping did not end in 30 seconds");
else if (result.ExitCode != 0)
    Logger.Warn($"ping failed with exit code {result.ExitCode}");
else
    Logger.Info(result.StandardOutput);
```

**Example of `RunFlat`.** The same checks, with single values, two environment variables and an encoding.

```csharp
bool ok = cmd.RunFlat(@"C:\tools\my-tool.exe",
    out int exitCode, out string stdout, out string stderr, out bool timedOut, out bool truncated,
    out string message,
    arguments: "--verbose",
    timeoutMs: 60000,
    environmentVariablesText: "MY_FLAG=1\nANOTHER_VAR=some value",
    outputEncodingName: "utf-8");

if (!ok)
    Logger.Error($"Could not run my-tool: {message}");
else if (timedOut || exitCode != 0)
    Logger.Error($"my-tool failed: {stderr}");
else
    Logger.Info(stdout);
```

### Handle a program that hangs

```csharp
if (!cmd.Run(@"C:\tools\some-slow-tool.exe", out CommandResult result, out string message, timeoutMs: 30000))
{
    Logger.Error($"Could not run the tool: {message}");
}
else if (result.TimedOut)
{
    // some-slow-tool.exe (and the child processes that Windows let us end) were ended after
    // 30 seconds. StandardOutput and StandardError have what was read before that.
    Logger.Error($"The tool hangs. Its last output: {result.StandardOutput}");
}
```

### Set environment variables

```csharp
var env = new Dictionary<string, string> { ["MY_FLAG"] = "1" };
if (!cmd.Run(@"C:\tools\my-tool.exe", out CommandResult result, out string message, environmentVariables: env))
    Logger.Error($"Could not run my-tool: {message}");
```

### See why a program did not run

```csharp
if (!cmd.Run(@"C:\no-such-dir\does-not-exist.exe", out CommandResult result, out string message))
    Logger.Error($"Could not run the program: {message}");
```

**Limits**

- **`true` means that the program ran, not that it worked.** Look at `TimedOut` first, then at `ExitCode`.
- **After a timeout, the exit code means nothing.** It is 0 then, so 0 alone does not prove that the program worked.
- **`timeoutMs` = -1, the default, waits without end.** A number below -1 gives `false`. A call can take up to about 5 seconds longer
  than `timeoutMs`, while Windows ends the program and the last output arrives.
- **A timeout ends the program and its child processes, but this is not a guarantee.** Windows can refuse to end a child. See
  [Timeouts and processes that stay](#timeouts-and-processes-that-stay).
- **A process that outlives the program is not ended.** When it keeps the output open, the call waits 5 more seconds and
  `OutputTruncated` is `true`. To start something that must keep running, use
  [`StartFireAndForget`](FireAndForget.md#startfireandforget-startfireandforgetwithenvironment).
- **Give the full path of the program.** Windows looks for a name without a path, or a relative one, in the folder of the host program,
  in the current folder of the host program, in the Windows folders, and then in PATH. It does *not* look in `workingDirectory`. An
  attacker who can put a file in one of these places can get it run in place of the program that you mean.
- **A `.bat` or `.cmd` file runs through cmd.exe, because Windows does that.** So that `arguments` cannot run other commands, the result is
  `false` when they have one of `& | < > ^ %` or a line break, also inside quotes. A quoted path with spaces is accepted, and
  `"C:\R&D\x.txt"` and `100%` are not. You can pass such text in an environment variable or a file, but the batch file must
  then handle it with care itself. **This does not make text from outside safe:** when the batch file uses it as `%NAME%`, cmd.exe
  reads `&` and `|` in it as commands again. Do not use text from outside with `%NAME%` in a batch file.
- **A `.bat` or `.cmd` file cannot work in a network folder.** The result is `false` for a `workingDirectory` that starts with `\\`, and also when
  you give no full `workingDirectory` and the current folder of the host program is such a folder. An `.exe` can work in a network
  folder. See [Work with files in a network folder](#work-with-files-in-a-network-folder).
- **A path that names a pipe is refused**, as `fileName` and as `workingDirectory`. A path such as `\\.\pipe\name` or
  `\\server\pipe\name` is not a file or a folder but a pipe of another program, and already the question if it exists can connect
  to that program.
- Output above about 4 million characters (about 8 MB) for each of the two streams is cut off, and `OutputTruncated` is `true`. Output that is not in ASCII can come
  back garbled when you do not give the encoding of the program. See
  [Output that is missing or garbled](#output-that-is-missing-or-garbled).
- A NUL character in an input gives `false`, and so does an environment variable with an empty name or a `=` in its name.
- `Run`: `environmentVariables` with a `null` key gives `false`. A `Dictionary<string, string>` cannot have one, but a dictionary of
  your own that is filled with data from outside can.
- `RunFlat`: a wrong line in `environmentVariablesText`, or an encoding name that .NET does not know, gives `false` before
  anything runs. See [Environment variables and encoding as text](#environment-variables-and-encoding-as-text).

## RunShellCommand, RunShellCommandFlat

- `RunShellCommand`: Runs a command through cmd.exe, waits until it ends, and gives its exit code and output as one object. Use it for
  pipes, redirection, shell built-ins, or `.bat` and `.cmd` files.
- `RunShellCommandFlat`: The same, with a separate output for each value.

**In:** command, and then

- `RunShellCommand`: [allowedPrograms = null] [workingDirectory = null] [timeoutMs = -1] [environmentVariables = null] [outputEncoding = null]
- `RunShellCommandFlat`: [allowedProgramsCsv = null] [workingDirectory = null] [timeoutMs = -1] [environmentVariablesText = null] [outputEncodingName = null]

**Out:**

- `RunShellCommand`: result, with `ExitCode`, `StandardOutput`, `StandardError`, `TimedOut` and `OutputTruncated`
- `RunShellCommandFlat`: exitCode, standardOutput, standardError, timedOut, outputTruncated

**Example of `RunShellCommand`.** The automation writes the names of all log files to a file, which needs redirection.

```csharp
if (!cmd.RunShellCommand("dir *.log > filelist.txt", out CommandResult result, out string message, workingDirectory: @"C:\Temp"))
    Logger.Error($"Could not run the command: {message}");
else if (result.TimedOut || result.ExitCode != 0)
    Logger.Warn($"dir failed: {result.StandardError}");
```

**Example of `RunShellCommandFlat`.** Only `robocopy` and `findstr` may run.

```csharp
bool ok = cmd.RunShellCommandFlat("robocopy C:\\data \\\\share\\data /mir",
    out int exitCode, out string stdout, out string stderr, out bool timedOut, out bool truncated,
    out string message,
    allowedProgramsCsv: "robocopy, findstr");

if (!ok)
    Logger.Error(message); // such as a program that is not in the list, or a wrong environment line or encoding name
else if (timedOut || exitCode >= 8) // robocopy: 8 and higher is an error
    Logger.Error($"robocopy failed with exit code {exitCode}");
```

### Allow only some programs

`RunShellCommand` runs its input as it is, so everything that gets into the command runs. When a part of the command can change,
give `allowedPrograms`. cmd runs the parts between `&`, `&&`, `|` and `||` as separate commands, and *every* part must start with an
allowed program. If not, the result is `false` and nothing runs:

```csharp
var allowed = new[] { "robocopy", "findstr" };

if (!cmd.RunShellCommand("robocopy C:\\data \\\\share\\data /mir", out CommandResult result, out string message, allowedPrograms: allowed))
    Logger.Error(message); // a part starts another program: message says which part
```

What an entry allows, and what is refused: [The rules of allowedPrograms](#the-rules-of-allowedprograms).

### Work with files in a network folder

cmd.exe cannot work in a folder that starts with `\\`. Use a mapped drive letter, or a local folder and full paths in the command:

```csharp
if (!cmd.RunShellCommand(@"dir \\server\share\*.log > C:\Temp\filelist.txt", out CommandResult result, out string message, workingDirectory: @"C:\Temp"))
    Logger.Error($"Could not run the command: {message}");
```

**Limits**

- **Never pass text from outside into `command`.** It runs as it is. Each part that does not come from the automation itself (the
  content of a file, input of a user, the body of an email, an answer from the web) can have shell operators, and cmd runs all of
  them. Use [`Run`](#run-runflat) with an `.exe` when you do not need pipes, redirection or built-ins, check everything that can
  change yourself, and think about `allowedPrograms`. An environment variable does not help: cmd puts the value of `%NAME%`
  into the command before it reads the operators.
- **`allowedPrograms` protects against mistakes and typing errors. It is not a sandbox.** It does not limit the arguments, the redirections
  and the child processes of an allowed program. **Do not list `cmd`, `call`, `start`, `if` or `for`:** they run any
  program. See [The rules of allowedPrograms](#the-rules-of-allowedprograms).
- **Without `allowedPrograms`, cmd looks in the working folder first** for a program name without a path, and then in PATH.
- `RunShellCommandFlat`: **an empty `allowedProgramsCsv`, or one with only commas, means that there is no check.** With
  `RunShellCommand`, an empty array allows nothing.
- **`true` means that the command ran, not that it worked.** Look at `TimedOut` first, then at `ExitCode`. A program in the command that does
  not exist gives `true` too: cmd.exe itself ran, and tells it with the exit code and the error output.
- **After a timeout, the exit code means nothing.** It is 0 then, so 0 alone does not prove that the command worked.
- **`timeoutMs` = -1, the default, waits without end.** A number below -1 gives `false`. A call can take up to about 5 seconds longer
  than `timeoutMs`, while Windows ends the command and the last output arrives.
- **A timeout ends the command and its child processes, but this is not a guarantee.** Windows can refuse to end a child. See
  [Timeouts and processes that stay](#timeouts-and-processes-that-stay).
- **A process that outlives the command is not ended**, such as one from `start /b`. When it keeps the output open, the call waits 5
  more seconds and `OutputTruncated` is `true`. To start something that must keep running, use
  [`StartFireAndForget`](FireAndForget.md#startfireandforget-startfireandforgetwithenvironment).
- **A network folder is refused.** With a `workingDirectory` that starts with `\\` (a network folder, `\\?\`, `\\.\`, also a pipe
  such as `\\.\pipe\name`), cmd would write a warning, work in `C:\Windows`, and still succeed. So the result is `false` and nothing
  starts. The same holds when you give no full `workingDirectory` and the current folder of the host program is such a folder.
  The registry value `DisableUNCCheck` lets cmd work in a network folder, but the component does not read it: the folder is refused on
  such a computer too.
- It needs `cmd.exe`, so it works only on Windows. It always takes the one in System32, never one from PATH, and starts it as
  `cmd /d /s /c "command"`: `/d` skips the `AutoRun` scripts of the registry, and with `/s` cmd removes only the outer quotes. So
  the command runs exactly as you wrote it, also with a `"` in it or a backslash at the end.
- Output above about 4 million characters (about 8 MB) for each of the two streams is cut off, and `OutputTruncated` is `true`. Output that is not in ASCII can come
  back garbled when you do not give the encoding of the program. See
  [Output that is missing or garbled](#output-that-is-missing-or-garbled).
- A NUL character in an input gives `false`, and so does an environment variable with an empty name or a `=` in its name.
- `RunShellCommand`: `environmentVariables` with a `null` key gives `false`. A `Dictionary<string, string>` cannot have one, but a
  dictionary of your own that is filled with data from outside can.
- `RunShellCommandFlat`: a wrong line in `environmentVariablesText`, or an encoding name that .NET does not know, gives `false`
  before anything runs. See [Environment variables and encoding as text](#environment-variables-and-encoding-as-text).

## The rules of allowedPrograms

`allowedPrograms` checks the program of every part of the command. `&`, `&&`, `|`, `||` and a line break separate the parts. If one
program is not allowed, the result is `false` and nothing runs. Upper and lower case are the same.

- **An entry with a folder** (`C:\Windows\System32\robocopy.exe`) allows only a command with that same path, extension included. It
  does not allow the bare name `robocopy`.
- **A bare entry** allows only a bare name in the command, not a path. Entry `robocopy.exe` allows `robocopy.exe` and `robocopy`. Entry
  `robocopy` allows only `robocopy`, so `dir` does not allow a `dir.exe`.
- **For a bare name, cmd takes the program from PATH**, not from the working folder: the component sets
  `NoDefaultCurrentDirectoryInExePath` for the command and everything that it starts. For a name without an extension, cmd can
  find another type first: under entry `robocopy.exe`, the command `robocopy` starts a `robocopy.com` or `robocopy.bat` that is
  earlier in PATH. Use a full path in the entry and in the command to be sure of the file.
- **Text that cmd reads in another way than the check is refused:**
  - a `%` anywhere
  - a `^` outside quotes in a command with a pipe
  - a `^` before a line break
  - a carriage return inside a line
  - a quote joined to other text in the program
  - one of `^ / , ; = ( ) < > @` in a program without quotes

  So `@robocopy`, `robocopy>log.txt` and `2>&1` are refused. `robocopy a b > log.txt` is accepted.
- **Shell built-ins** that you use, such as `dir`, must be in the list too.
- **The message** has the number of the part and the name of the program, never the arguments, because they can hold a password.
- **It is not a sandbox.** It protects against mistakes and typing errors. The arguments, the redirections and the child processes of an allowed program are not
  limited. **Do not list `cmd`, `call`, `start`, `if` or `for`: they run any program.** For anything with text from outside, use
  [`Run`](#run-runflat) with an `.exe`, without a shell, and check the text yourself first.
- **`RunShellCommandFlat`** takes the list as text with commas, so a path with a comma cannot be an entry. A text that is empty or
  has only commas means that there is no check.

| `allowedPrograms` | Command | Result |
|---|---|---|
| `robocopy.exe` | `robocopy.exe a b` or `robocopy a b` | runs |
| `robocopy.exe` | `robocopy.bat a b` | refused |
| `robocopy` | `robocopy a b` | runs |
| `robocopy` | `robocopy.exe a b` | refused: list `robocopy.exe` |
| `dir` | `dir.exe` | refused |
| `robocopy` | `C:\Temp\robocopy.exe a b` | refused |
| `C:\Windows\System32\robocopy.exe` | `C:\Windows\System32\robocopy.exe a b` | runs |
| `C:\Windows\System32\robocopy.exe` | `robocopy a b` | refused |
| `C:\Program Files\App\tool.exe` | `"C:\Program Files\App\tool.exe" /x` | runs |
| `robocopy` | `robocopy %SOURCE% b` | refused: put the value itself in the command |
| `robocopy` | `robocopy a b > log.txt` | runs |
| `robocopy` | `robocopy>log.txt`, `@robocopy`, `robocopy a b 2>&1` | refused |
| `echo`, `findstr` | `echo a ^& b \| findstr a` | refused: use `echo "a & b"` |

## Timeouts and processes that stay

**A timeout ends the whole process tree**, not only the program that you started. So a batch file that takes too long normally leaves
no child processes behind. This is not a guarantee:

- Windows can refuse to end a child, for example one with more rights.
- A child whose parent has already ended is no longer found as a part of the tree.

`TimedOut` is then `true`, the exit code is 0, and the outputs have what was read before the end.
[`RunElevated`](Elevated.md#runelevated) has other rules after a timeout.

**A process that outlives the program does not hang the call.** The program can end by itself while a process that it started still
has the output open (`start /b`, a background service). The call then waits 5 more seconds, and returns the real exit code and the
output so far, with `TimedOut` `false` and `OutputTruncated` `true`. After a timeout, the result is a timeout as always. The other
process is not stopped.

```csharp
// Returns about 5 seconds after cmd has ended. server.exe keeps running.
if (!cmd.RunShellCommand(@"start /b C:\tools\server.exe", out CommandResult result, out string message))
    Logger.Error($"Could not start the server: {message}");
```

Use [`StartFireAndForget`](FireAndForget.md#startfireandforget-startfireandforgetwithenvironment) to start something that must keep running.

## Output that is missing or garbled

**`OutputTruncated` is `true` when some output is missing**, for one of two reasons:

- **The output is too long.** The component keeps about 4 million characters (about 8 MB) for each of the two streams, so that a
  program that writes without end cannot use all memory. The end of the text is then replaced with a notice. The output is read in
  small blocks, so one very long text without a line break cannot pass the limit either.
- **Another process kept the output open** after the program ended. The text is the output so far, without a notice. See
  [Timeouts and processes that stay](#timeouts-and-processes-that-stay).

**Output that is not in ASCII can come back garbled.** The component reads the output with the default encoding of the system. When
the program writes another one, such as UTF-8, give it:

```csharp
if (!cmd.Run(@"C:\tools\tool-writing-utf8.exe", out CommandResult result, out string message, outputEncoding: Encoding.UTF8))
    Logger.Error($"Could not run the tool: {message}");
else if (result.OutputTruncated)
    Logger.Warn("Some output is missing");
```

## Environment variables and encoding as text

`RunFlat`, `RunShellCommandFlat` and
[`StartFireAndForgetWithEnvironment`](FireAndForget.md#startfireandforget-startfireandforgetwithenvironment) take text and give single
values in place of objects. All of these inputs are optional: `null` is the same as leaving out the object.

| Object | In place of it |
|---|---|
| `CommandResult` | the outputs `exitCode`, `standardOutput`, `standardError`, `timedOut`, `outputTruncated` |
| `IDictionary<string, string>` | `environmentVariablesText`: one `NAME=VALUE` on each line |
| `Encoding` | `outputEncodingName`: a name that `Encoding.GetEncoding` knows, such as `"utf-8"` |
| `string[]` | `allowedProgramsCsv`: names with a comma between them |

- **A wrong value gives `false` with a message, before anything runs:** a line without `=` or with an empty name, an encoding name that
  .NET does not know, or a program that is not allowed.
- Empty lines in `environmentVariablesText` are skipped. A value cannot have a line break. The message names a wrong line by its number, never by its text.
- .NET does not know `"utf-7"`. Code pages such as `"windows-1252"` work only when the host program registered
  `CodePagesEncodingProvider`.
- They have their own names and are not overloads, so that the method list of a designer never shows two methods with the same name.
