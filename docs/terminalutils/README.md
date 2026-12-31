# TerminalAutomation

A Pega Robot Studio-ready component (`TerminalUtils`) for terminal-style
console applications that expose text poorly through normal UI automation.
Like every component in this suite, it honors the never-throws contract:
invalid input and runtime failures return `False` with a descriptive
message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `TerminalAutomation`
- Assembly: `TerminalAutomation`

See the [Documentation](Documentation/README.md) folder for an example of
every method, with its limits. **Read [Before you use it](#before-you-use-it) first.**

**Why this exists alongside `CommandLineUtils`.** `CommandLineUtils`
deliberately hides a launched process's console window and captures its
stdout as a redirected pipe — perfect for a run-to-completion command, but
unable to represent the live, cursor-addressed, self-overwriting screen of
an interactive console/curses-style TUI app (a piped capture would contain
every in-place redraw appended sequentially, not the final rendered
screen). `TerminalUtils` instead attaches to a target process's real Win32
console screen buffer (`AttachConsole`/`GetConsoleScreenBufferInfo`/
`ReadConsoleOutputW`) and reads it the way a human looking at the window
would — with the real advantage that this works even when the console
window is minimized, unfocused, or not currently visible.

**Not full 3270/5250 terminal emulation.** Per this component's own scope,
"rows and fields as JSON" uses a heuristic split (runs of 2+ whitespace
characters as column boundaries) rather than true attribute-based field
parsing — good enough for typical command-line/legacy-host table-style
output, not a terminal-emulation-grade field parser.

**"Preserve ANSI" is reconstruction, not passthrough.** Windows keeps only the
color of each character, never the original escape bytes.
`CaptureScreenText(processId, preserveAnsi: true, ...)` makes equivalent color
codes from these colors; it does not, and cannot, reproduce the target's original
byte-for-byte output. See [`CaptureScreenText`](Documentation/ReadAndCapture.md#capturescreentext).

**Tests.** `TerminalUtils.Tests` covers the pure logic and the argument
guards on any OS. The tests with real consoles need a signed-in Windows desktop;
elsewhere they are skipped.

## Before you use it

- **A closed target window ends your automation.** During each call, the whole
  robot process belongs to the console of the target for some milliseconds
  (longer when the console is slow). If somebody closes that window at that
  moment, Windows ends every process of the console, so also the robot. No
  code inside the robot can prevent it. This is an accepted limit of the
  component, and no fix is planned. The wait methods attach again for each
  poll, so a long wait with a short `pollIntervalMs` has the most risk. Tell
  users not to close the window while the automation runs, and use a longer `pollIntervalMs`.
- **Text from outside can submit a line.** Use `WriteTextWithoutControls` for
  each value that the automation did not make itself. It cannot make a value
  safe for a shell: `&`, `|`, `%` and quotes keep their meaning there.
- **The text goes to the console, not to one program.** All programs that share
  the console read the same input, and each of them can read what you type,
  also a password.
- **The screen can hold secrets.** `CaptureScreenText` and
  `ReadScreenRowsJson` return all visible text, also a password or a key that
  the program shows. Think before you log it.

## Types

### `TerminalRowInfo`
The JSON shape produced by `ReadScreenRowsJson`: `RowIndex`, `Text`
(right-trimmed of the buffer's trailing padding spaces), `Fields` (the
heuristic whitespace-based column split).

## Constructors

| Constructor | Description |
|---|---|
| `TerminalUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `TerminalUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Attach Lifecycle

Examples and limits: [Start and attach](Documentation/StartAndAttach.md)

| Method | Signature | Description |
|---|---|---|
| `IsConsoleAttachable` | `bool IsConsoleAttachable(int processId, out bool attachable, out string message)` | Checks whether the calling process can attach to the given process's console, via a real attach/detach cycle. `True` means that the check ran: the answer is in `attachable`, and `message` says why it is no. `False` means that the check gave no answer, for example because the console did not react in 10 seconds. |
| `StartConsoleProcess` | `bool StartConsoleProcess(string fileName, string arguments, string workingDirectory, out int processId, out string message)` | Starts a new process with its own console window, also when the robot has a console. Give the full path. For a `.bat` or `.cmd` file, `arguments` with a line break or a special character of `cmd.exe` are refused. |

### Read — Screen Buffer

Examples and limits: [Read and capture](Documentation/ReadAndCapture.md)

| Method | Signature | Description |
|---|---|---|
| `GetCursorPosition` | `bool GetCursorPosition(int processId, out int row, out int column, out string message)` | Gets the cursor's 0-based row/column within the console's visible viewport. |
| `ReadScreenRowsJson` | `bool ReadScreenRowsJson(int processId, out string json, out string message)` | Reads the visible viewport as a JSON array of `TerminalRowInfo` rows, each with a heuristic field split. |

### Capture — Plain Text

Examples and limits: [Read and capture](Documentation/ReadAndCapture.md)

| Method | Signature | Description |
|---|---|---|
| `CaptureScreenText` | `bool CaptureScreenText(int processId, bool preserveAnsi, out string text, out string message)` | Captures the visible viewport as plain text, one line per row, optionally with re-synthesized ANSI color codes. |

### Wait — Prompt / Text Pattern

Examples and limits: [Wait and detect a change](Documentation/WaitAndDetectChange.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForScreenText` | `bool WaitForScreenText(int processId, string pattern, bool useRegex, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Polls the visible screen text until it contains `pattern` (or matches it as a regular expression), or the timeout elapses. After `False`, `timedOut` tells a timeout from an error: `message` has text for both. |
| `WaitForScreenTextSimple` | `bool WaitForScreenTextSimple(int processId, string pattern, bool useRegex, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output, so it cannot tell a timeout from an error. |

### Detect — Screen Change

Examples and limits: [Wait and detect a change](Documentation/WaitAndDetectChange.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForScreenChange` | `bool WaitForScreenChange(int processId, int timeoutMs, int pollIntervalMs, out bool changed, out bool timedOut, out string message)` | Captures a baseline, then polls until a later capture differs, or the timeout elapses. After `False`, `timedOut` tells a timeout from an error: `message` has text for both. |
| `WaitForScreenChangeSimple` | `bool WaitForScreenChangeSimple(int processId, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `changed`/`timedOut` outputs, so it cannot tell a timeout from an error. |

### Write — Console Input

Examples and limits: [Write input](Documentation/WriteInput.md)

| Method | Signature | Description |
|---|---|---|
| `WriteText` | `bool WriteText(int processId, string text, out string message)` | Injects text as keystrokes directly into the console's input buffer via `WriteConsoleInputW` — works even if the window is unfocused/minimized. |
| `WriteTextWithoutControls` | `bool WriteTextWithoutControls(int processId, string text, out string message)` | Same as `WriteText`, but refuses a text with a control character (line break, tab, Esc, Ctrl+C, ...), and types nothing then. For values from outside. |
| `WriteLine` | `bool WriteLine(int processId, string text, out string message)` | Same as `WriteText`, appending a trailing carriage return so a shell/REPL submits the line. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.
Read also [Before you use it](#before-you-use-it).

- **Never throws.** Invalid input and runtime failures return `False` with
  a descriptive message.
- **`True` and `False` are not always the whole answer.** `True` from `IsConsoleAttachable` means
  that the check ran. `False` from a wait can be a timeout or an error. `False` from a write
  method does not always mean that nothing was typed. See the limits of these methods.
- **Every method that uses a console attaches, does its work, and detaches.** Windows
  attaches the ENTIRE robot process (the Pega Robot Runtime host) to one console, not only
  the calling thread. Nothing stays attached between two calls, and calls at the same
  time take turns.
- **The robot's own console.** A robot that is **alone** in its console loses it with
  the first call. Each call also removes the Ctrl+C handlers that a console robot has set
  (`Console.CancelKeyPress`). A robot without a console, such as Robot Studio, has none
  afterwards. How to get your handler back, and what else a call changes:
  [The robot's own console](Documentation/StartAndAttach.md#the-robots-own-console).
- **Ctrl+C and Ctrl+Break in the target do not end the robot.** For how long this works:
  [The robot's own console](Documentation/StartAndAttach.md#the-robots-own-console).
- **Time limits.** After `StartConsoleProcess`, the first read, write or wait can wait for the
  console until the process is 5 seconds old. A call returns `False` after 10 seconds when the console of
  the target does not answer. **Until that console answers or ends, all other calls that use a console
  return `False` too.** See [Time limits of a call](Documentation/StartAndAttach.md#time-limits-of-a-call).
- **Visible viewport, not full scrollback.** Every read/capture method
  operates on the console's currently-visible window rectangle
  (`srWindow`), not the full scrollback buffer — reading the whole
  scrollback is a possible future extension, not supported today.
- **Windows Terminal** works: starting, attaching, reading, waiting and typing
  were tested with version 1.25 as the default terminal of Windows 11.
- **Methods with their own limits.** Read them before you use the method:
  - Attach Lifecycle: [`IsConsoleAttachable`](Documentation/StartAndAttach.md#isconsoleattachable), [`StartConsoleProcess`](Documentation/StartAndAttach.md#startconsoleprocess)
  - Read — Screen Buffer: [`GetCursorPosition`](Documentation/ReadAndCapture.md#getcursorposition), [`ReadScreenRowsJson`](Documentation/ReadAndCapture.md#readscreenrowsjson)
  - Capture — Plain Text: [`CaptureScreenText`](Documentation/ReadAndCapture.md#capturescreentext)
  - Wait — Prompt / Text Pattern: [`WaitForScreenText`](Documentation/WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple), [`WaitForScreenTextSimple`](Documentation/WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple)
  - Detect — Screen Change: [`WaitForScreenChange`](Documentation/WaitAndDetectChange.md#waitforscreenchange-waitforscreenchangesimple), [`WaitForScreenChangeSimple`](Documentation/WaitAndDetectChange.md#waitforscreenchange-waitforscreenchangesimple)
  - Write — Console Input: [`WriteText`](Documentation/WriteInput.md#writetext), [`WriteTextWithoutControls`](Documentation/WriteInput.md#writetextwithoutcontrols), [`WriteLine`](Documentation/WriteInput.md#writeline)
