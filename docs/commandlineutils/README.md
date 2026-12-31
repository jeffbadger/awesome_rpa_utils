# CommandLineAutomation

A Pega Robot Studio-ready component (`CommandLineUtils`) that runs external
commands/processes and captures their exit code, standard output, and
standard error.

- Target frameworks: `net8.0-windows` and `net10.0-windows`
- Namespace: `CommandLineAutomation`
- Assembly: `CommandLineAutomation`

To find a method by what you want to do, use the
[cross-reference](../../CrossReference.md#commandlineutils). The
[Documentation](Documentation/README.md) folder has an example of every method,
with its limits.

Command execution only: finding, inspecting, or killing a process this
component didn't start is out of scope, reserved for a possible future
`ProcessUtils` component.

## Types

### `CommandResult`
The result of running a command: `ExitCode` (int), `StandardOutput` (string),
`StandardError` (string), `TimedOut` (bool), and `OutputTruncated` (bool) —
`TimedOut` is `true` when the process was killed for exceeding the requested
timeout, in which case `StandardOutput`/`StandardError` hold whatever was
captured before the kill. `OutputTruncated` is `true` when some output is
missing: it was cut off at the capture limit (~8 MB per stream, the tail is
replaced with a truncation notice), or the program ended while a process that
it started kept the output open (no notice, see
[Output that is missing or garbled](Documentation/Run.md#output-that-is-missing-or-garbled)).

## Constructors

| Constructor | Description |
|---|---|
| `CommandLineUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `CommandLineUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Run

Examples and limits: [Run](Documentation/Run.md)

| Method | Signature | Description |
|---|---|---|
| `Run` | `bool Run(string fileName, out CommandResult result, out string message, string arguments = null, string workingDirectory = null, int timeoutMs = -1, IDictionary<string, string> environmentVariables = null, Encoding outputEncoding = null)` | Runs an executable directly (no shell), waits for it to exit, and captures its exit code, stdout, and stderr (capped, see `OutputTruncated`). Returns True if the process ran, not if it worked: check `TimedOut`, then `ExitCode`. Never throws. |
| `RunFlat` | `bool RunFlat(string fileName, out int exitCode, out string standardOutput, out string standardError, out bool timedOut, out bool outputTruncated, out string message, string arguments = null, string workingDirectory = null, int timeoutMs = -1, string environmentVariablesText = null, string outputEncodingName = null)` | Same as `Run`, but with scalar outputs instead of `CommandResult`, a `NAME=VALUE`-per-line `environmentVariablesText` instead of `IDictionary`, and an `outputEncodingName` (e.g. `"utf-8"`) instead of `Encoding`. Distinctly named, not an overload of `Run`. |
| `RunShellCommand` | `bool RunShellCommand(string command, out CommandResult result, out string message, string[] allowedPrograms = null, string workingDirectory = null, int timeoutMs = -1, IDictionary<string, string> environmentVariables = null, Encoding outputEncoding = null)` | Runs a command through `cmd.exe /d /s /c`, waits for it to exit, and captures its exit code, stdout, and stderr. Use for pipes, redirection, shell built-ins, or `.bat`/`.cmd` files. When `allowedPrograms` is supplied, every top-level command segment must start with an allowed program or nothing runs. Never pass text from outside into `command`. Refuses a network folder as `workingDirectory`. Returns True if the command ran, not if it worked: check `TimedOut`, then `ExitCode`. Never throws. |
| `RunShellCommandFlat` | `bool RunShellCommandFlat(string command, out int exitCode, out string standardOutput, out string standardError, out bool timedOut, out bool outputTruncated, out string message, string allowedProgramsCsv = null, string workingDirectory = null, int timeoutMs = -1, string environmentVariablesText = null, string outputEncodingName = null)` | Same as `RunShellCommand`, but with scalar outputs, a comma-separated `allowedProgramsCsv` instead of `string[]`, `environmentVariablesText` instead of `IDictionary`, and `outputEncodingName` instead of `Encoding`. Distinctly named, not an overload of `RunShellCommand`. |

### Elevated

Examples and limits: [Elevated](Documentation/Elevated.md)

| Method | Signature | Description |
|---|---|---|
| `RunElevated` | `bool RunElevated(string fileName, out int exitCode, out bool timedOut, out string message, string arguments = null, string workingDirectory = null, int timeoutMs = -1)` | Runs an `.exe`, `.com`, `.bat` or `.cmd` file, given by its full path, elevated (UAC prompt) and waits for it to exit. Output cannot be captured for an elevated process. Check `timedOut`, not `exitCode`, to detect a timeout. Without admin rights a `workingDirectory` is refused, and after a timeout child processes keep running with admin rights: the result is then True with text in `message`. The arguments of a batch file are not checked. Returns True if the process ran, not if it worked; never throws. |

### Fire and Forget

Examples and limits: [Fire and Forget](Documentation/FireAndForget.md)

| Method | Signature | Description |
|---|---|---|
| `StartFireAndForget` | `bool StartFireAndForget(string fileName, out int processId, out string message, string arguments = null, string workingDirectory = null, IDictionary<string, string> environmentVariables = null)` | Starts a process without redirecting output or waiting for it to exit, and returns its process ID immediately. Console executables get no console window. Returns True if the process was started; never throws. |
| `StartFireAndForgetWithEnvironment` | `bool StartFireAndForgetWithEnvironment(string fileName, out int processId, out string message, string arguments = null, string workingDirectory = null, string environmentVariablesText = null)` | Same as `StartFireAndForget`, but with a `NAME=VALUE`-per-line `environmentVariablesText` instead of `IDictionary`. Distinctly named, not an overload of `StartFireAndForget`. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **Every method returns `bool` with an `out string message`** and never throws. Bad arguments, a missing
  program, a start that Windows refuses and a cancelled UAC prompt all give `false`, and `message` then
  says why in words. A missing program is an error here, not a normal "not found" result as in the
  components that look for windows and dialogs.
- **`true` means that the program ran, not that it worked.** `false` means that it could not be run at
  all. `true` with `TimedOut`/`timedOut` set means that it ran, but took longer than its timeout and was
  ended. So look at the timeout first and then at the exit code: **after a timeout, the exit code means
  nothing**. `StartFireAndForget` does not wait, so there `true` means only that the program was started.
- **`RunElevated` can give `true` with text in `message`:** after a timeout without admin rights, it says
  that processes may still be running with admin rights.
- **`timeoutMs = -1`**, the default, means wait without end, for every method that accepts it. After a timeout, a
  call can take up to about 5 seconds more. A timeout ends the whole process tree, but this is not a
  guarantee: see [Timeouts and processes that stay](Documentation/Run.md#timeouts-and-processes-that-stay).
- **Never pass text from outside into a shell command.** `RunShellCommand` runs `command` as it is, with
  every shell operator in it. Use `Run` with an `.exe` when you do not need a shell. `allowedPrograms`
  protects against mistakes, and is not a sandbox: see
  [The rules of allowedPrograms](Documentation/Run.md#the-rules-of-allowedprograms).
- **Batch files run through cmd.exe.** `Run` and `StartFireAndForget` refuse arguments that cmd.exe could
  read as another command. **`RunElevated` does not check them**, and the command would have admin rights.
- **Give the full path of a program.** Windows looks for a bare or relative `fileName` in several folders and
  in PATH, not in `workingDirectory`, and an attacker can put a file there. `RunElevated` accepts only a
  full path.
- **A path that names a pipe of another program is refused**, such as `\\.\pipe\name`, as a program and as a
  `workingDirectory`.
- **`RunFlat`, `RunShellCommandFlat` and `StartFireAndForgetWithEnvironment`** have text and single values in
  place of objects, for a designer that cannot make these objects. They have their own names and are not
  overloads, so that a method picker never shows two methods with the same name. A wrong line or name gives
  `false` before anything runs. See
  [Environment variables and encoding as text](Documentation/Run.md#environment-variables-and-encoding-as-text).
- **A NUL character is refused** in every text input, and so is an environment
  variable name that is empty or has a `=`. Windows ends a text at a NUL, so a
  value with one could add another variable, such as `PATH`.
- **Messages do not hold arguments or environment values**, so that a password
  does not reach a log. A message can have a program name, a path or the name
  of a variable. A malformed line of `environmentVariablesText` is named by its
  number. A value there cannot have a line break.
- **Methods with their own limits.** Read them before you use the method:
  - Run: [`Run`](Documentation/Run.md#run-runflat), [`RunFlat`](Documentation/Run.md#run-runflat), [`RunShellCommand`](Documentation/Run.md#runshellcommand-runshellcommandflat), [`RunShellCommandFlat`](Documentation/Run.md#runshellcommand-runshellcommandflat)
  - Elevated: [`RunElevated`](Documentation/Elevated.md#runelevated)
  - Fire and Forget: [`StartFireAndForget`](Documentation/FireAndForget.md#startfireandforget-startfireandforgetwithenvironment), [`StartFireAndForgetWithEnvironment`](Documentation/FireAndForget.md#startfireandforget-startfireandforgetwithenvironment)
