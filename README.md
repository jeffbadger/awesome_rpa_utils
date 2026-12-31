# Awesome RPA Utils

27 .NET components for **Pega Robot Studio** that automate the Windows desktop: mouse, keyboard, windows, dialogs, OCR,
files, archives, JSON, queues, state machines and more. Each one is a separate DLL that you put on a Robot Studio design surface.

This repository has the **releases** and the **documentation**. The source code is not here.

## Download

Get the newest version from the [Releases](https://github.com/jeffbadger/awesome_rpa_utils/releases/latest) page:

| File | For |
|---|---|
| `AwesomeRpaUtils-net8.0-vX.Y.Z.zip` | Robot Runtime or an app on .NET 8 |
| `AwesomeRpaUtils-net10.0-vX.Y.Z.zip` | Robot Runtime or an app on .NET 10 |
| `AwesomeRpaUtils.*.nupkg` | A .NET project: one NuGet package for each component |
| `AwesomeRpaUtils-Documentation-vX.Y.Z.zip` | This documentation, to read offline: the same content as the folder `Help` |
| `SHA256SUMS.txt` | To check the files that you downloaded |

Each of the two .NET zips also has the libraries that some components need, the Component Browser, the REST code generator and
the documentation as web pages: extract the zip once, and open `Help\index.html`. Next to each DLL is an `.xml` file with short
descriptions, which code editors such as Visual Studio show.

The files are not signed. After the download, right-click the zip, select **Properties**, tick **Unblock**, and then extract it.
To check a file, compare its line in `SHA256SUMS.txt` with the output of `Get-FileHash FILE`.

## Use it

- **Read the help:** extract the zip, and open `Help\index.html` in a browser. It needs no internet.
- **Robot Studio:** extract the zip for your .NET version, add the DLLs that you need to the Toolbox, and drag a component onto
  an automation. If a component needs a library, take it from `AwesomeRpaUtils-SupportLibraries.zip`.
- **.NET project:** put the `.nupkg` files in one folder, add that folder as a package source in `nuget.config`, and run
  `dotnet add package AwesomeRpaUtils.WindowAutomation`.

A public method does not throw when something goes wrong. It returns `false` and gives the reason in `message`, so that your
automation can handle it. "Nothing found" is a normal result and not an error.

## Components

The [cross-reference](CrossReference.md) lists every property, method and event on one page.

| Component | Assembly | Description |
|---|---|---|
| [archiveutils](docs/archiveutils/README.md) | `ArchiveAutomation` | Creates, extracts, inspects, and validates ZIP archives, with zip-slip and zip-bomb protection and independent CRC-32 verification built in. |
| [browserinterruptutils](docs/browserinterruptutils/README.md) | `BrowserInterruptAutomation` | Watches for known popups inside a web browser on background threads and dismisses them while the automation is busy: JavaScript `alert`/`confirm`/`prompt`/`beforeunload` dialogs and in-page overlays such as cookie banners, via UI Automation (headless browsers unsupported; partly verified in Edge, Chrome and Firefox). |
| [clipboardutils](docs/clipboardutils/README.md) | `ClipboardAutomation` | Saves and restores everything on the clipboard (every format, not just text), pastes text without destroying what was there, waits for the clipboard to change, reads or sets a list of files, and keeps a searchable history of the last N copies. |
| [commandlineutils](docs/commandlineutils/README.md) | `CommandLineAutomation` | Runs external commands/processes and captures their exit code, stdout, and stderr, including elevated and fire-and-forget launches. |
| [datacontractutils](docs/datacontractutils/README.md) | `DataContractAutomation` | Defines a typed named-value contract during initialization, then provides strict scalar getters/setters and atomic JSON/DataTable updates at runtime. |
| [dialogutils](docs/dialogutils/README.md) | `DialogAutomation` | Finds and dismisses native dialogs by button text/control ID via `BM_CLICK`, without moving the cursor, and fills them in: text boxes, check boxes, radio buttons, drop-downs, and Open/Save As file dialogs. |
| [eventlogutils](docs/eventlogutils/README.md) | `EventLogAutomation` | Reads, queries, waits for, writes, and exports/imports Windows Event Log entries via `EventLogReader`/`EventLog`. |
| [filewatchutils](docs/filewatchutils/README.md) | `FileWatchAutomation` | Coordinates with files produced by other applications: wait for existence/deletion/change/stability/unlock, watch for filesystem events, atomically move/replace/claim files, hash files, and read file metadata. |
| [interruptutils](docs/interruptutils/README.md) | `InterruptAutomation` | Watches for known popups on background threads and dismisses them while the automation is busy (for example during a long wait), by rules on title, message, and process. |
| [jsonutils](docs/jsonutils/README.md) | `JsonAutomation` | Reads, updates, validates, and transforms JSON via real JSONPath, replacing the native Json component's dot-notation-only path support. |
| [keyboardutils](docs/keyboardutils/README.md) | `KeyboardAutomation` | Injects keyboard input via `SendInput`: key presses, combos, typed text, and a clipboard-paste fallback; queries key/modifier state. |
| [localqueueutils](docs/localqueueutils/README.md) | `LocalQueueAutomation` | Persists variable-count local JSON, text, or file work and exposes a designer-friendly lease/process/complete loop without a Pega collection proxy. |
| [mouseutils](docs/mouseutils/README.md) | `MouseAutomation` | Moves, clicks, drags, and scrolls the mouse via `SendInput`/`SetCursorPos`; controls cursor appearance, visibility, and confinement. |
| [ocrutils](docs/ocrutils/README.md) | `OcrAutomation` | Recognizes text from the screen or an image file via `Windows.Media.Ocr`, with plain-text and positioned-result options. |
| [reconciliationutils](docs/reconciliationutils/README.md) | `ReconciliationAutomation` | Reconciles two JSON datasets or DataTables by business key and reports matches, differences, records missing on one side, duplicate keys and unusable rows, with exact decimal, text, Boolean, currency-gated money and explicit-format date and instant comparison and scalar results for routing. |
| [resourcelockutils](docs/resourcelockutils/README.md) | `ResourceLockAutomation` | Locks on named resources (a legacy login, a license seat, a shared workbook) that any thread can release and that every robot on a machine shares, including Server Bots under other Windows accounts: token-owned leases that end on their own if a holder crashes or hangs, single locks or pools with a capacity. |
| [screencaptureutils](docs/screencaptureutils/README.md) | `ScreenCaptureAutomation` | Captures the screen, a region, or a window to a file/clipboard; compares captures against a baseline; annotates or redacts saved screenshots. |
| [serviceutils](docs/serviceutils/README.md) | `ServiceAutomation` | Queries, starts, stops, restarts, and configures the startup type of Windows services. |
| [sessionutils](docs/sessionutils/README.md) | `SessionAutomation` | Reports on and acts on Windows session/workstation state: session identity/kind, enumeration, connect state, lock/desktop availability, idle time, and deliberate lock/disconnect actions. |
| [stackutils](docs/stackutils/README.md) | `StackAutomation` | Holds variable-count text, JSON, or file-reference work in an instance-local, in-memory LIFO stack without a collection proxy. |
| [statemachineutils](docs/statemachineutils/README.md) | `StateMachineAutomation` | Models a process as states, triggers, and guarded transitions declared in JSON or method calls, with events on every state change and optional crash-safe persistence, so a long-running flow can resume where it stopped. |
| [terminalutils](docs/terminalutils/README.md) | `TerminalAutomation` | Reads and interacts with a target process's live console screen buffer: visible-screen capture, cursor position, waiting for a prompt or a screen change, keystroke injection, and starting/attaching to a console process. |
| [textextractutils](docs/textextractutils/README.md) | `TextExtractAutomation` | Extracts labelled, typed fields (invoice numbers, totals, dates, IBANs) and fixed-width tables from email, OCR or screen text without writing regular expressions, with OCR-tolerant labels, exact culture-independent values and a reason for every field it cannot read. |
| [uiautomationutils](docs/uiautomationutils/README.md) | `UIAutomation` | Finds and drives modern (WinUI3/UWP/WPF/browser-hosted) UI via Windows UI Automation, for controls WindowUtils/DialogUtils can't see. |
| [valuestoreutils](docs/valuestoreutils/README.md) | `ValueStoreAutomation` | Holds freeform named values with forgiving typed getters, dot-notation path access, wildcard key search, and JSON interop, without a schema to define or seal. |
| [windowutils](docs/windowutils/README.md) | `WindowAutomation` | Enumerates, locates, moves/resizes, activates, and closes windows via the Win32 window APIs. |
| [wineventutils](docs/wineventutils/README.md) | `WinEventAutomation` | Watches Windows UI events via `SetWinEventHook` and delivers them the moment they happen: synchronous `WaitForX` calls or background subscriptions polled with `GetNextEvent`. |

## Tools

- **Component Browser** shows the components of a release zip, with their methods and examples.
- **[REST code generator](tools/README.md)** makes a Robot Studio component from an OpenAPI file, a Postman or Bruno
  collection, or a curl command.

## Help and security

Open an [issue](https://github.com/jeffbadger/awesome_rpa_utils/issues) for a question or a bug. For a security problem, do not
open an issue: see the [Security Policy](SECURITY.md).

## License

MIT, see [LICENSE](LICENSE).
