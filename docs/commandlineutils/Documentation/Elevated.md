# Elevated

[Find a method](../../../CrossReference.md#commandlineutils-elevated) · [Exact signatures](../README.md#elevated) · [All pages](README.md)

Run a program with admin rights. If your program has no admin rights itself, Windows asks the user for consent first
(the User Account Control prompt).

> [!WARNING]
> **What you start here gets admin rights.** Do not put text from outside in the arguments, and read the [limits](#runelevated) about
> batch files and about timeouts first.

**On this page:** [RunElevated](#runelevated)

## RunElevated

Runs an `.exe`, `.com`, `.bat` or `.cmd` file with admin rights, waits until it ends, and gives its exit code. It cannot give the output.

**In:** fileName [arguments = null] [workingDirectory = null] [timeoutMs = -1]

**Out:** exitCode, timedOut

| Result | `timedOut` | `message` | Meaning |
|---|---|---|---|
| `true` | `false` | *(empty)* | The program ran and ended. `exitCode` says if it worked. |
| `true` | `true` | *(empty)* | It took too long. `exitCode` means nothing. |
| `true` | `true` | *text* | The same, and your program has no admin rights: processes may still be running with admin rights. |
| `false` | `false` | *text* | The program did not run, for example because the file is missing or the user cancelled the prompt. |

**Example.** The automation runs an installer that needs admin rights.

```csharp
if (!cmd.RunElevated(@"C:\installers\setup.exe", out int exitCode, out bool timedOut, out string message, "/quiet", timeoutMs: 300000))
{
    Logger.Error($"Could not run the installer: {message}");
}
else if (timedOut)
{
    // Ended after 300 seconds. exitCode means nothing here.
    Logger.Error("The installer took too long");
    if (message != null) Logger.Error(message); // processes that setup.exe started may still be running
}
else if (exitCode != 0)
{
    // The installer ran to its end, but reported a failure. There is no output to read.
    Logger.Error($"The installer failed with exit code {exitCode}");
}
```

### Install an `.msi` file

Start `msiexec.exe` by its full path, with `/i` and the file:

```csharp
if (!cmd.RunElevated(@"C:\Windows\System32\msiexec.exe", out int exitCode, out bool timedOut, out string message,
        "/i \"C:\\installers\\setup.msi\" /quiet", timeoutMs: 300000))
    Logger.Error($"Could not run msiexec: {message}");
```

### Get the output of an elevated command

Let the command write to a file, and read that file afterwards. Delete the old file first, and read the new one only when the command
worked. Else you can read the output of an earlier run.

```csharp
string file = @"C:\temp\priv.txt";
System.IO.File.Delete(file);

if (!cmd.RunElevated(@"C:\Windows\System32\cmd.exe", out int exitCode, out bool timedOut, out string message,
        "/c whoami /priv > " + file, timeoutMs: 60000))
    Logger.Error($"Could not run the command: {message}");
else if (timedOut || exitCode != 0)
    Logger.Error("The command did not work");
else
    Logger.Info(System.IO.File.ReadAllText(file));
```

**Limits**

- **The arguments of a `.bat` or `.cmd` file are not checked**, in contrast to [`Run`](Run.md#run-runflat). cmd.exe reads `& | < > ^ %` in
  them, and could run another command with admin rights. **Do not put text from outside in them.** A file or an environment variable
  does not make such text safe either: when the batch file uses it as `%NAME%`, cmd.exe reads `&` and `|` in it as commands again.
- **If your program has no admin rights itself, a timeout ends the elevated program, but not the processes that it started. They keep running
  with admin rights.** The result is still `true` with `timedOut` `true`, and `message` says that they may still be running.
  - For a `.bat` or `.cmd` file only `cmd.exe` is ended, not a program that the batch file started.
  - In a test on Windows the program itself ended. Windows can refuse that too: `timedOut` is then still `true`, and the program can
    still be running.
- If your program has admin rights, a timeout ends the child processes too, but this is not a guarantee: Windows can refuse to end one, and a
  child whose parent has already ended is not found.
- **`true` means that the program ran, not that it worked.** Look at `timedOut` first, then at `exitCode`.
- **After a timeout, `exitCode` means nothing.** It is -1 or the code of the ended program. Look at `timedOut` to find a timeout, not at
  `exitCode`: a program can end with every code by itself.
- **The time that the consent prompt is open does not count for `timeoutMs`.** The time starts when the user has answered. A robot without
  a user can wait there without end.
- **`timeoutMs` = -1, the default, waits without end.** A number below -1 gives `false`. A call can take up to about 5 seconds longer
  than `timeoutMs`, while Windows ends the program.
- **There is no output**, only the exit code. Windows does not allow it for a program that starts with admin rights (`UseShellExecute = true` and
  `Verb = "runas"`). See [Get the output of an elevated command](#get-the-output-of-an-elevated-command).
- **Only a full path is accepted:** `C:\tools\setup.exe` or `\\server\share\setup.exe`. Every name that depends on PATH, the current
  folder or the current drive is refused, also `setup.exe`, `C:setup.exe` and `\setup.exe`: a file that somebody put there could be the
  one that gets admin rights. Device paths (`\\?\`, `\\.\`) are refused too.
- **Only `.exe`, `.com`, `.bat` and `.cmd` files that exist are accepted.** All else is refused, such as `.msi`, `.lnk`, `.msc` and a name
  without an extension: Windows would start the program that belongs to the type, or another file with the same name, with admin
  rights. The check is on the name, not on the content of the file. For an `.msi` file, see
  [Install an `.msi` file](#install-an-msi-file).
- **If your program has no admin rights, a `workingDirectory` is refused.** Windows would start the program in
  `C:\Windows\System32` instead, so the result is `false`, with a `message`, and nothing starts. Leave it out, and use full paths in the
  arguments and in the batch file. (With User Account Control turned off, Windows can possibly pass the folder on for a user without
  admin rights. It is refused there too.)
- If your program has admin rights, the folder is passed on:
  - A `.bat` or `.cmd` file cannot work in a folder that starts with `\\`. The result is `false`, as with `Run`, also for an
    empty or relative folder when the current folder of your program is such a folder. Use a mapped drive letter.
  - An `.exe` starts in such a folder. `cmd.exe` given as `fileName` is an `.exe`: it starts, and works in `C:\Windows`.
- Without a `workingDirectory`, the program starts in the current folder of your program if that has admin rights, and else in
  `C:\Windows\System32`.
- **A path that names a pipe is refused**, as `fileName` and as `workingDirectory`. A path such as `\\.\pipe\name` or
  `\\server\pipe\name` is not a file or a folder but a pipe of another program, and already the question if it exists can connect
  to that program.
- A NUL character in an input gives `false`.
- **Not tested:** the consent prompt itself and its Cancel button. The tests ran with the prompt switched off.
