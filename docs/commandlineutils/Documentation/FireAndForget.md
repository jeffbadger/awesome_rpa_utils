# Fire and Forget

[Find a method](../../../CrossReference.md#commandlineutils-fire-and-forget) · [Exact signatures](../README.md#fire-and-forget) · [All pages](README.md)

Start a program that keeps running, while the automation goes on.

**For every method on this page**

- **`true` means only that the program was started.** The component does not see what happens after that.
- When the result is `false`, `message` says why, and `processId` is 0. The methods never throw, also for a missing program.

**On this page:** [StartFireAndForget, StartFireAndForgetWithEnvironment](#startfireandforget-startfireandforgetwithenvironment)

## StartFireAndForget, StartFireAndForgetWithEnvironment

- `StartFireAndForget`: Starts a program, does not wait for it, and gives its process ID at once.
- `StartFireAndForgetWithEnvironment`: The same, with the environment variables as text, for a designer that cannot make an `IDictionary`.

**In:** fileName [arguments = null] [workingDirectory = null], and then

- `StartFireAndForget`: [environmentVariables = null]
- `StartFireAndForgetWithEnvironment`: [environmentVariablesText = null], one `NAME=VALUE` on each line

**Out:** processId

**Example of `StartFireAndForget`.** The automation starts a long synchronization and goes on.

```csharp
if (!cmd.StartFireAndForget(@"C:\sync\background-sync.exe", out int pid, out string message))
    Logger.Error($"Could not start the synchronization: {message}");
// The automation goes on at once, and background-sync.exe keeps running on its own.
// To find a window that it opened later, use WindowUtils.FindWindowsByProcessId(pid).
```

**Example of `StartFireAndForgetWithEnvironment`.** The same program, with two environment variables.

```csharp
if (!cmd.StartFireAndForgetWithEnvironment(@"C:\sync\background-sync.exe",
        out int pid, out string message,
        environmentVariablesText: "SYNC_MODE=fast\nLOG_LEVEL=verbose"))
    Logger.Error($"Could not start the synchronization: {message}");
```

### See why a program did not start

```csharp
if (!cmd.StartFireAndForget(@"C:\no-such-dir\does-not-exist.exe", out int pid, out string message))
    Logger.Error($"Could not start the program: {message}");
```

**Limits**

- **`true` means only that the program was started**, not that it works or still runs.
- **You cannot check on the program afterwards** with this component: not if it still runs, not its exit code, and you cannot end it.
  Use [`Run`](Run.md#run-runflat) or [`RunShellCommand`](Run.md#runshellcommand-runshellcommandflat) when you must wait for the
  program and look at its result. They also give its output, which these methods do not.
- **Give the full path of the program.** Windows looks for a name without a path, or a relative one, in the folder of the host program,
  in the current folder of the host program, in the Windows folders, and then in PATH. It does *not* look in `workingDirectory`. An
  attacker who can put a file in one of these places can get it run in place of the program that you mean.
- **A `.bat` or `.cmd` file runs through cmd.exe, because Windows does that.** So that `arguments` cannot run other commands, the result is
  `false` when they have one of `& | < > ^ %` or a line break, also inside quotes. A quoted path with spaces is accepted, and
  `"C:\R&D\x.txt"` and `100%` are not. You can pass such text in an environment variable or a file, but the batch file must
  then handle it with care itself. **This does not make text from outside safe:** when the batch file uses it as `%NAME%`, cmd.exe
  reads `&` and `|` in it as commands again. Do not use text from outside with `%NAME%` in a batch file.
- **A `.bat` or `.cmd` file cannot work in a network folder**, because cmd.exe would work in `C:\Windows`. The result is `false` for a
  `workingDirectory` that starts with `\\`, and also when you give no full `workingDirectory` and the current folder of the host program is
  such a folder. Use a mapped drive letter. An `.exe` can work in a network folder.
- **A path that names a pipe is refused**, as `fileName` and as `workingDirectory`. A path such as `\\.\pipe\name` or
  `\\server\pipe\name` is not a file or a folder but a pipe of another program, and already the question if it exists can connect
  to that program.
- A console program gets no console window (`CreateNoWindow`), so nothing flashes on the desktop of the robot.
- A NUL character in an input gives `false`, and so does an environment variable with an empty name or a `=` in its name.
- `StartFireAndForget`: `environmentVariables` with a `null` key gives `false`. A `Dictionary<string, string>` cannot have one, but a
  dictionary of your own that is filled with data from outside can.
- `StartFireAndForgetWithEnvironment`: a line without `=` or with an empty name gives `false` before anything starts. See
  [Environment variables and encoding as text](Run.md#environment-variables-and-encoding-as-text).
