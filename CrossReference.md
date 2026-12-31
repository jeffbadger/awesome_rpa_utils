# PME Cross-Reference

A single searchable index of every **PME** — Property, Method, and Event —
exposed by every component in this repository. Use it to answer "does
anything in this library already do X" without opening 27 different
READMEs: `Ctrl+F` for a method name, a keyword from what you're trying to
do, or a parameter name, or jump straight to a component from the
quick-reference table below.

Each component is a self-contained Pega Robot Studio `.csproj` (see the
[root README](README.md) for how they fit together, and each component's
own README/Documentation folder for full usage scenarios and examples).

## How to read this page

- **A method returns `true` or `false`, has a `message` that says why it failed, and never throws.** Where a method is different, its row says so.
- **no message**: the method does not tell you why it failed. **Outputs** then says what it returns.
- **Inputs**: `[ ]` is optional. `[steps, delay]` in one bracket: give both or none. `[durationMs = 500]`: it is 500 when you leave it out. **or** starts another way to call the same method.
- **Outputs** names what you get besides the result and `message`. A dash means: nothing else.
- **Can throw:** this property can stop the automation with an error. The text after it says when.
- **Has limits**: open the member and read its limits before you use it.

The name of a member opens its example and its limits. The exact C# signatures are in the README of each component.

## Quick Reference

| Component | Assembly | Methods | Props | Events | What it does |
|---|---|---|---|---|---|
| [ArchiveUtils](#archiveutils) | `ArchiveAutomation` | 18 (21 rows) | 0 | 0 | Creates, extracts, inspects, and validates ZIP archives, with zip-slip/zip-bomb protection and CRC-32 verification. |
| [BrowserInterruptUtils](#browserinterruptutils) | `BrowserInterruptAutomation` | 23 | 0 | 4 | Watches for known popups inside a web browser (JavaScript `alert`/`confirm`/`prompt` dialogs and in-page overlays such as cookie banners) and dismisses them via UI Automation while the automation is busy. |
| [ClipboardUtils](#clipboardutils) | `ClipboardAutomation` | 33 | 1 | 0 | Saves and restores everything on the clipboard (all formats), pastes text without destroying what was there, waits for the clipboard to change, reads or sets a file list, and keeps a searchable history of the last N copies. |
| [CommandLineUtils](#commandlineutils) | `CommandLineAutomation` | 7 | 0 | 0 | Runs external commands/processes and captures exit code, stdout, and stderr — including elevated and fire-and-forget launches. |
| [DataContractUtils](#datacontractutils) | `DataContractAutomation` | 36 | 7 | 0 | A typed named-value contract defined at initialization, then sealed, with strict scalar getters/setters at runtime. |
| [DialogUtils](#dialogutils) | `DialogAutomation` | 21 | 0 | 0 | Finds and dismisses native dialogs by button text/control ID via `BM_CLICK`, and fills them in: text boxes, check boxes, radio buttons, drop-downs, and Open/Save As file dialogs. |
| [EventLogUtils](#eventlogutils) | `EventLogAutomation` | 21 | 0 | 0 | Reads, queries, waits for, writes, and exports/imports Windows Event Log entries. |
| [FileWatchUtils](#filewatchutils) | `FileWatchAutomation` | 28 | 0 | 5 | Waits for file existence/deletion/change/stability/unlock, watches for filesystem events, and atomically moves/replaces/claims files. |
| [InterruptUtils](#interruptutils) | `InterruptAutomation` | 19 | 0 | 4 | Watches for known popups on background threads and dismisses them while the automation is busy, such as during a long wait. |
| [JsonUtils](#jsonutils) | `JsonAutomation` | 24 | 3 | 0 | Reads, updates, validates, and transforms JSON via real JSONPath. |
| [KeyboardUtils](#keyboardutils) | `KeyboardAutomation` | 16 (17 rows) | 0 | 0 | Injects keyboard input via `SendInput` — key presses, combos, typed text — and queries key/modifier state. |
| [LocalQueueUtils](#localqueueutils) | `LocalQueueAutomation` | 21 | 3 | 0 | A persistent, machine-local work queue with a lease/process/complete loop, for variable-count work without a Pega collection proxy. |
| [MouseUtils](#mouseutils) | `MouseAutomation` | 92 (99 rows) | 0 | 0 | Moves, clicks, drags, and scrolls the mouse; controls cursor appearance, visibility, and confinement. |
| [OcrUtils](#ocrutils) | `OcrAutomation` | 11 | 0 | 0 | Recognizes text from the screen or an image file via `Windows.Media.Ocr`. |
| [ReconciliationUtils](#reconciliationutils) | `ReconciliationAutomation` | 31 | 0 | 0 | Reconciles two JSON datasets or DataTables by business key and reports matches, differences, records missing on one side, duplicate keys and unusable rows, with exact decimal, text, Boolean, currency-gated money and explicit-format date and instant comparison and scalar results for routing. |
| [ResourceLockUtils](#resourcelockutils) | `ResourceLockAutomation` | 11 | 0 | 0 | Locks on named resources (a legacy login, a license seat, a shared workbook) that any thread can release and that every robot on a machine shares, including Server Bots under other Windows accounts: token-owned leases that end on their own if a holder crashes or hangs, single locks or pools with a capacity. |
| [ScreenCaptureUtils](#screencaptureutils) | `ScreenCaptureAutomation` | 28 (34 rows) | 1 | 0 | Captures the screen/region/window to file or clipboard; compares against a baseline; annotates/redacts saved screenshots. |
| [ServiceUtils](#serviceutils) | `ServiceAutomation` | 26 (27 rows) | 0 | 0 | Queries, starts, stops, restarts, pauses/resumes, and configures the startup type of Windows services. |
| [SessionUtils](#sessionutils) | `SessionAutomation` | 31 | 0 | 0 | Reports on and acts on Windows session/workstation state — identity, kind, connect state, lock, idle time. |
| [StackUtils](#stackutils) | `StackAutomation` | 13 | 1 | 0 | An instance-local, in-memory LIFO stack for variable-count RPA work. |
| [StateMachineUtils](#statemachineutils) | `StateMachineAutomation` | 29 | 4 | 5 | Models a process as states, triggers, and guarded transitions declared in JSON or method calls, with events on every state change and optional crash-safe persistence. |
| [TerminalUtils](#terminalutils) | `TerminalAutomation` | 12 | 0 | 0 | Reads a console app's live screen buffer and injects keystrokes into it, for terminal UIs normal UI automation can't see. |
| [TextExtractUtils](#textextractutils) | `TextExtractAutomation` | 17 | 0 | 0 | Extracts labelled, typed fields (invoice numbers, totals, dates, IBANs) and fixed-width tables from email, OCR or screen text without writing regular expressions, with OCR-tolerant labels, exact culture-independent values and a reason for every field it cannot read. |
| [UIAutomationUtils](#uiautomationutils) | `UIAutomation` | 55 (57 rows) | 0 | 0 | Finds and drives modern (WinUI3/UWP/WPF/browser-hosted) UI via Windows UI Automation. |
| [ValueStoreUtils](#valuestoreutils) | `ValueStoreAutomation` | 49 | 2 | 0 | A freeform key/value bag with forgiving typed conversion and dot-notation access into JSON-shaped values. |
| [WindowUtils](#windowutils) | `WindowAutomation` | 38 | 0 | 0 | Enumerates, locates, moves/resizes, activates, and closes windows via Win32 window APIs. |
| [WinEventUtils](#wineventutils) | `WinEventAutomation` | 30 (33 rows) | 0 | 0 | Watches Windows UI events via `SetWinEventHook` and delivers them instantly — synchronous waits or background subscriptions. |

*"Methods" counts the names. "Rows" (where different) counts every overload, as in the README of the component. On this page, all overloads of a method share one row.*

---

## ArchiveUtils

Creates, reads, changes, merges and extracts ZIP archives, with or without a password. Protects against archives that write outside your folder or fill your disk.

**Namespace:** `ArchiveAutomation` | **Assembly:** `ArchiveAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/archiveutils/README.md) · [Examples and limits](docs/archiveutils/Documentation/README.md)

**An archive from another party can be damaged, encrypted or malicious.** Read [Extraction safety](docs/archiveutils/Documentation/ExtractionSafety.md) before you extract one.

**Jump to:** [Create & Publish](#archiveutils-create--publish) · [Create Encrypted](#archiveutils-create-encrypted) · [Extract](#archiveutils-extract) · [Extract — Single File](#archiveutils-extract--single-file) · [Extract Encrypted](#archiveutils-extract-encrypted) · [Inspect](#archiveutils-inspect) · [Validate](#archiveutils-validate) · [Diagnostic Bundles](#archiveutils-diagnostic-bundles) · [Update Existing Archive](#archiveutils-update-existing-archive) · [Merge](#archiveutils-merge)

### ArchiveUtils: Create & Publish

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`CreateArchive`](docs/archiveutils/Documentation/CreateExtract.md#createarchive) | sourceDirectoryPath, archivePath, overwrite, includeBaseDirectory, normalizeTimestamps, normalizedTimestampUtcIso8601 | – | Creates a ZIP archive from the content of a folder. The archive appears only when it is complete. **Has limits.** |

### ArchiveUtils: Create Encrypted

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`CreateEncryptedArchive`](docs/archiveutils/Documentation/CreateExtract.md#createencryptedarchive) | sourceDirectoryPath, archivePath, password, overwrite, includeBaseDirectory, useLegacyZipCrypto | – | Creates a ZIP archive with a password from the content of a folder, with AES-256. **`useLegacyZipCrypto: true` is weak and cannot detect changes:** only for old tools. **Has limits.** |

### ArchiveUtils: Extract

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ExtractArchive`](docs/archiveutils/Documentation/CreateExtract.md#extractarchive) | archivePath, destinationDirectoryPath, overwrite, maxTotalExpandedSizeBytes, maxCompressionRatio [maxEntryCount], preserveTimestamps | – | Extracts an archive to a folder. Extracts nothing when the archive declares more than a limit. **`0` is the default limit (1 GiB, 100:1, 10,000 entries), and `-1` is no limit.** Without `maxEntryCount`, the limit is 10,000 entries. **Has limits.** |
| [`ExtractArchiveSimple`](docs/archiveutils/Documentation/CreateExtract.md#extractarchivesimple) | archivePath, destinationDirectoryPath, overwrite | – | The same, with the default limits: 1 GiB, 100:1 and 10,000 entries. Keeps the times of the files. **Has limits.** |

### ArchiveUtils: Extract — Single File

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ExtractSingleFile`](docs/archiveutils/Documentation/CreateExtract.md#extractsinglefile) | archivePath, entryFullName, destinationDirectoryPath, overwrite, maxExpandedSizeBytes, maxCompressionRatio | – | Extracts one entry by its exact name, with the same protection. **`0` is the default limit (1 GiB, 100:1), and `-1` is no limit.** **Has limits.** |
| [`ExtractFirstMatchingFile`](docs/archiveutils/Documentation/CreateExtract.md#extractfirstmatchingfile) | archivePath, entryNamePattern, destinationDirectoryPath, overwrite, maxExpandedSizeBytes, maxCompressionRatio | matchedEntryName | Extracts the first entry whose name matches a pattern such as `*.csv`, with the same protection. **`0` is the default limit (1 GiB, 100:1), and `-1` is no limit.** **Has limits.** |

### ArchiveUtils: Extract Encrypted

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ExtractArchiveWithPassword`](docs/archiveutils/Documentation/CreateExtract.md#extractarchivewithpassword) | archivePath, destinationDirectoryPath, password, overwrite, maxTotalExpandedSizeBytes, maxCompressionRatio [maxEntryCount]<br>**or** archivePath, destinationDirectoryPath, password, overwrite, maxTotalExpandedSizeBytes, maxCompressionRatio, allowLegacyZipCrypto | – | Extracts an archive with a password, with the same protection as `ExtractArchive`. **Refuses ZipCrypto, unless `allowLegacyZipCrypto` is `true`: then nothing protects those entries against changes.** No way to call it has both this input and `maxEntryCount`, so a ZipCrypto archive of more than 10,000 entries cannot be extracted. **`0` is the default limit (1 GiB, 100:1, 10,000 entries), and `-1` is no limit.** **Has limits.** |

### ArchiveUtils: Inspect

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ListArchiveContentsJson`](docs/archiveutils/Documentation/Inspect.md#listarchivecontentsjson) | archivePath | json | Lists every entry as a JSON array, without extracting anything. **Has limits.** |
| [`TryGetArchiveMetadata`](docs/archiveutils/Documentation/Inspect.md#trygetarchivemetadata) | archivePath | entryCount, totalUncompressedBytes, totalCompressedBytes, hasEncryptedEntries | Gives the number of entries, the total sizes that the archive declares, and if any entry is encrypted. |

### ArchiveUtils: Validate

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ValidateArchiveCrc`](docs/archiveutils/Documentation/Validate.md#validatearchivecrc) | archivePath | allEntriesValid | Compares the content of every entry that is not encrypted with its CRC-32. **`true` means that the check ran:** `allEntriesValid` has the answer. It is also `true` when encrypted entries were skipped. **Has limits.** |
| [`ValidateArchiveCrcJson`](docs/archiveutils/Documentation/Validate.md#validatearchivecrcjson) | archivePath | json | The same, with both CRC-32 values and the status of each file as JSON. **`true` means that the check ran:** `json` has the answer. **Has limits.** |
| [`HasEncryptedEntries`](docs/archiveutils/Documentation/Validate.md#hasencryptedentries) | archivePath | hasEncryptedEntries | Looks for an encrypted entry, and stops at the first one. Needs no password. **`true` means that the check ran:** `hasEncryptedEntries` has the answer. **Has limits.** |

### ArchiveUtils: Diagnostic Bundles

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`CreateDiagnosticBundle`](docs/archiveutils/Documentation/DiagnosticBundles.md#creatediagnosticbundle) | sourceFilePathsCsv, outputArchivePath, overwrite, manifestText | – | Zips a list of files, with an optional text as `manifest.txt` (numbering any colliding source file). The bundle appears only when it is complete. **Has limits.** |
| [`CreateDiagnosticBundleSimple`](docs/archiveutils/Documentation/DiagnosticBundles.md#creatediagnosticbundlesimple) | sourceFilePathsCsv, outputDirectoryPath | createdArchivePath | The same, without a manifest. The file name gets the date and time, and you get its path. **Has limits.** |

### ArchiveUtils: Update Existing Archive

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`AddOrReplaceFilesInArchive`](docs/archiveutils/Documentation/UpdateMerge.md#addorreplacefilesinarchive) | archivePath, sourceFilePathsCsv, entryNamesCsv | – | Adds files to an archive that exists. Any existing file entry that extracts to the same file is replaced under the new name. Refuses updates that risk damaging other encrypted files. **Has limits.** |
| [`RemoveArchiveEntry`](docs/archiveutils/Documentation/UpdateMerge.md#removearchiveentry) | archivePath, entryFullName | – | Removes one entry from an archive, by its exact name. Refuses updates that risk damaging other encrypted files. **Has limits.** |
| [`RenameArchiveEntry`](docs/archiveutils/Documentation/UpdateMerge.md#renamearchiveentry) | archivePath, entryFullName, newEntryName | – | Renames one entry. Its content and time stay the same. Refuses a target that extracts to the same file as another entry, and refuses updates that risk damaging other encrypted files. **Has limits.** |

### ArchiveUtils: Merge

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`MergeArchives`](docs/archiveutils/Documentation/UpdateMerge.md#mergearchives) | firstArchivePath, secondArchivePath, outputArchivePath, overwrite | – | Makes a new archive with every entry of two archives, numbering file-name collisions using extraction's same-file rule, and does not change those two. **Has limits.** |

## BrowserInterruptUtils

Watches for known popups inside a web browser on its own background threads and dismisses them while the automation is busy, for example during a long wait. `InterruptUtils` cannot see these popups. Describe each popup with a rule (name, message text, role, owning process, plus the element to click), `Start`, and carry on; outcomes are reported through events and a queryable log.

**Namespace:** `BrowserInterruptAutomation` | **Assembly:** `BrowserInterruptAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/browserinterruptutils/README.md) · [Examples and limits](docs/browserinterruptutils/Documentation/README.md)

**The page decides what matches.** Any page, advertisement or iframe can show a popup with the text that your rule looks for, and the rule then presses its button. Without a list of sites, a rule works on each site. Read [Security: what a rule can press](docs/browserinterruptutils/README.md#security-what-a-rule-can-press) before you write a rule.

**There are two kinds of popup, with their own rules:**

- `AddPageOverlay...` (scope `PageOverlay`): an element in the page. That is a JavaScript `alert`, `confirm` or `prompt`, a cookie banner, or a dialog that the page draws itself.
- `AddNativeDialog...` (scope `NativeDialog`): a window of its own, such as the *Leave site?* question (`beforeunload`) of Edge and Chrome.

It uses UI Automation. Headless browsers are not supported. The main behavior was measured in Edge 159, Chrome 159 and Firefox 162 with local test pages, not on real web sites or in Robot Studio: see [Notes & Caveats](docs/browserinterruptutils/README.md#notes--caveats).

**Jump to:** [Events](#browserinterruptutils-events) · [Rules](#browserinterruptutils-rules) · [Lifecycle](#browserinterruptutils-lifecycle) · [Results](#browserinterruptutils-results)

### BrowserInterruptUtils: Events

Every event is raised in the background, on a worker thread, and **never on the automation's thread**. One error comes on another background thread: see `InterruptError`. To read the same information without an event, use the methods under [Results](#browserinterruptutils-results).

| Event | When | Data that it carries |
|---|---|---|
| [`PopupDismissed`](docs/browserinterruptutils/Documentation/Events.md#popupdismissed) | A popup was dismissed by a rule: it is gone. On a worker thread. **Has limits.** | RuleName, Scope, Name, MessageText, Role, ProcessName, ProcessId, TargetInvoked, Attempts, TimestampUtc, Detail |
| [`PopupDismissFailed`](docs/browserinterruptutils/Documentation/Events.md#popupdismissfailed) | A popup matched a rule but could not be dismissed. `Detail` says why. On a worker thread. **Has limits.** | RuleName, Scope, Name, MessageText, Role, ProcessName, ProcessId, TargetInvoked, Attempts, TimestampUtc, Detail |
| [`PopupDetected`](docs/browserinterruptutils/Documentation/Events.md#popupdetected) | A popup matching a watch-only rule appeared. It is not touched. On a worker thread. **Has limits.** | RuleName, Scope, Name, MessageText, Role, ProcessName, ProcessId, TargetInvoked, Attempts, TimestampUtc, Detail |
| [`InterruptError`](docs/browserinterruptutils/Documentation/Events.md#interrupterror) | The handler has a problem, such as a rule that stopped itself because it dismissed too many popups, or a watch that another program stopped. On a worker thread; for a stopped watch, on another background thread. **Has limits.** | RuleName, Message, TimestampUtc |

### BrowserInterruptUtils: Rules

Each rule needs `processName` (such as `chrome`, `msedge` or `firefox`) and at least one more criterion. Every one that you set must match, and the first rule that matches wins.

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`AddNativeDialogDismissRuleByName`](docs/browserinterruptutils/Documentation/Rules.md#addnativedialogdismissrulebyname) | ruleName, nameContains, messageContains, processName, targetElementName [exactTargetElementName = true] [roleContains = null] | – | Dismisses a matching dialog window by pressing the element with this name. Not for `alert`, `confirm` or `prompt`. **Has limits.** |
| [`AddNativeDialogDismissRuleByAutomationId`](docs/browserinterruptutils/Documentation/Rules.md#addnativedialogdismissrulebyautomationid) | ruleName, nameContains, messageContains, processName, targetAutomationId [roleContains = null] | – | Dismisses a matching dialog window by pressing the element with this automation ID. Not for `alert`, `confirm` or `prompt`. **Has limits.** |
| [`AddNativeDialogCloseRule`](docs/browserinterruptutils/Documentation/Rules.md#addnativedialogcloserule) | ruleName, nameContains, messageContains, processName [roleContains = null] | – | Dismisses a matching dialog window by closing it. Not for `alert`, `confirm` or `prompt`. **Has limits.** |
| [`AddNativeDialogWatchOnlyRule`](docs/browserinterruptutils/Documentation/Rules.md#addnativedialogwatchonlyrule) | ruleName, nameContains, messageContains, processName [roleContains = null] | – | Only reports a matching dialog window (event and log). Never touches it. Not for `alert`, `confirm` or `prompt`. **Has limits.** |
| [`AddPageOverlayDismissRuleByName`](docs/browserinterruptutils/Documentation/Rules.md#addpageoverlaydismissrulebyname) | ruleName, nameContains, messageContains, processName, targetElementName [exactTargetElementName = true] [roleContains = null] [automationIdContains = null] | – | Dismisses a matching popup in the page, also an `alert`, `confirm` or `prompt`, by pressing the element with this name. **Has limits.** |
| [`AddPageOverlayDismissRuleByAutomationId`](docs/browserinterruptutils/Documentation/Rules.md#addpageoverlaydismissrulebyautomationid) | ruleName, nameContains, messageContains, processName, targetAutomationId [roleContains = null] [automationIdContains = null] | – | Dismisses a matching popup in the page by pressing the element with this automation ID. **Has limits.** |
| [`AddPageOverlayWatchOnlyRule`](docs/browserinterruptutils/Documentation/Rules.md#addpageoverlaywatchonlyrule) | ruleName, nameContains, messageContains, processName [roleContains = null] [automationIdContains = null] | – | Only reports a matching popup in the page (event and log). Never touches it. **Has limits.** |
| [`RemoveRule`](docs/browserinterruptutils/Documentation/Rules.md#removerule) | ruleName | – | Removes a rule and its dismissal count. No new dismissal starts after it returns, but one already issued may still take effect. Waits for a call under way, so a hung browser can delay it. **Has limits.** |
| [`ClearRules`](docs/browserinterruptutils/Documentation/Rules.md#clearrules) | – | – | Removes every rule and its dismissal count. The log is kept. No new dismissal starts after it returns, but one already issued may still take effect. Waits for a call under way, so a hung browser can delay it. **Has limits.** |
| [`SetRuleEnabled`](docs/browserinterruptutils/Documentation/Rules.md#setruleenabled) | ruleName, enabled | – | Turns a rule off or on. Off: no new dismissal starts after it returns, but one already issued may still take effect; it waits for a call under way, so a hung browser can delay it. On: also clears the stop of a rule that stopped itself. **Has limits.** |
| [`SetRuleSites`](docs/browserinterruptutils/Documentation/Rules.md#setrulesites) | ruleName, sites | – | Limits a rule to named sites, such as `shop.example`, `*.shop.example` or `http://intranet.example`, with commas between them. Empty removes the limit. Without `http://` an entry is only for `https` pages. Waits for a call under way, so a hung browser can delay it. **Has limits.** |
| [`ListRulesJson`](docs/browserinterruptutils/Documentation/Rules.md#listrulesjson) | – | rulesJson | Lists the rules as JSON, with their state, whether each has stopped itself, its dismissal count and its sites. |

### BrowserInterruptUtils: Lifecycle

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Start`](docs/browserinterruptutils/Documentation/Lifecycle.md#start) | [sweepIntervalMs = 1000] [overlaySweepIntervalMs = 2000] [maxAttempts = 3] [maxDismissalsPerMinute = 20] [maxOverlayNodes = 5000] [maxOverlayDepth = 50] | – | Starts watching in the background and dismissing popups that match a rule. Stops any other instance that still watches and has this guard, in this process or another, and first waits up to about 5 s for it. **Has limits.** |
| [`Stop`](docs/browserinterruptutils/Documentation/Lifecycle.md#stop) | – | – | Stops watching. Rules, counts and the log are kept. No new click or close starts after it returns, but one already issued may still take effect, and events may still come. Waits for a call under way, so a hung browser can delay it. Also `true` when it was not running. **Has limits.** |
| [`IsRunning`](docs/browserinterruptutils/Documentation/Lifecycle.md#isrunning) | – | returns `true` while watching, **no message** | Tells if the handler is watching. Another program can stop the watch. **Has limits.** |
| [`Pause`](docs/browserinterruptutils/Documentation/Lifecycle.md#pause) | – | – | Stops the handler from touching popups until `Resume`, without stopping the watch. No new dismissal starts after it returns, but one already issued may still take effect. Waits for a call under way, so a hung browser can delay it. **Has limits.** |
| [`Resume`](docs/browserinterruptutils/Documentation/Lifecycle.md#resume) | – | – | Lets the handler dismiss popups again after `Pause`, also those that appeared meanwhile and are still open. |

### BrowserInterruptUtils: Results

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetDismissalCount`](docs/browserinterruptutils/Documentation/Results.md#getdismissalcount) | ruleName | count | Gives how many popups a rule has dismissed. **Has limits.** |
| [`GetTotalDismissals`](docs/browserinterruptutils/Documentation/Results.md#gettotaldismissals) | – | total | Gives how many popups all rules have dismissed together. **Has limits.** |
| [`HasUnresolvedPopup`](docs/browserinterruptutils/Documentation/Results.md#hasunresolvedpopup) | – | hasUnresolvedPopup | Tells if a popup that a dismiss rule matched is still open: being retried, or given up on. **Has limits.** |
| [`GetLastEventJson`](docs/browserinterruptutils/Documentation/Results.md#getlasteventjson) | – | eventJson | Gives the most recent log entry as JSON, or `{}` when there is none. **Has limits.** |
| [`GetLogJson`](docs/browserinterruptutils/Documentation/Results.md#getlogjson) | maxEntries | logJson | Gives the most recent log entries as a JSON array, the oldest first. The log keeps the last 500. **Has limits.** |
| [`ClearLog`](docs/browserinterruptutils/Documentation/Results.md#clearlog) | – | – | Empties the log. Dismissal counts are kept. |

## ClipboardUtils

Saves and restores everything on the Windows clipboard (every format, not just text), pastes text without destroying what was there, waits for the clipboard to change, and reads or sets a list of files. Uses the raw Win32 clipboard (no OLE), so it works from any thread.

**Namespace:** `ClipboardAutomation` | **Assembly:** `ClipboardAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/clipboardutils/README.md) · [Examples and limits](docs/clipboardutils/Documentation/README.md)

**`true` from `PasteText` and `PasteTextToWindow` does not prove that the text arrived.** When the paste returns `false` because only the restore failed, the text is in the field already: read the field before a second try. Both are said at the methods.

**"Nothing there" is a success for the reads:** no text (`textAvailable` = `false`), no file list (`count` = 0), no item (`index` = -1), no copy (`exists` = `false`). But `DiscardSnapshot`, `RestoreClipboard` and the history methods with an index return `false` when the copy or item does not exist.

**Jump to:** [Properties](#clipboardutils-properties) · [Snapshots](#clipboardutils-snapshots) · [Text and paste](#clipboardutils-text-and-paste) · [Formats and change detection](#clipboardutils-formats-and-change-detection) · [File lists](#clipboardutils-file-lists) · [History](#clipboardutils-history)

### ClipboardUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`MaximumClipboardMegabytes`](docs/clipboardutils/Documentation/Properties.md#maximumclipboardmegabytes) | number | can be set | How many megabytes one read takes at most, and all snapshots together may hold: 1 to 1,024, 128 when not set. **Can throw:** setting a number outside the range stops the automation. No method sets it and returns `false` instead: set it in the designer, and check a number that comes from data before you set it. **Has limits.** |

### ClipboardUtils: Snapshots

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SaveClipboard`](docs/clipboardutils/Documentation/Snapshots.md#saveclipboard) | snapshotName [requireCompleteCopy = false] | – | Keeps a copy of every format on the clipboard under a name. Does not change the clipboard. **Has limits.** |
| [`RestoreClipboard`](docs/clipboardutils/Documentation/Snapshots.md#restoreclipboard) | snapshotName | – | Puts a saved copy back, replacing the clipboard's contents in every format, in the original order. The copy is kept. **Has limits.** |
| [`HasSnapshot`](docs/clipboardutils/Documentation/Snapshots.md#hassnapshot) | snapshotName | exists | Whether a copy with this name is being kept. |
| [`DiscardSnapshot`](docs/clipboardutils/Documentation/Snapshots.md#discardsnapshot) | snapshotName | – | Discards a copy, overwriting its bytes in memory. **Has limits.** |
| [`ClearSnapshots`](docs/clipboardutils/Documentation/Snapshots.md#clearsnapshots) | – | – | Discards every copy, overwriting their bytes in memory. **Has limits.** |
| [`GetSnapshotInfoJson`](docs/clipboardutils/Documentation/Snapshots.md#getsnapshotinfojson) | snapshotName | infoJson | Describes a copy as JSON: its formats and sizes, and anything left out and why. **Has limits.** |
| [`ListSnapshotsJson`](docs/clipboardutils/Documentation/Snapshots.md#listsnapshotsjson) | – | snapshotsJson | Lists the copies, oldest first, as JSON. |

### ClipboardUtils: Text and paste

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`PasteText`](docs/clipboardutils/Documentation/Paste.md#pastetext) | text [postPasteDelayMilliseconds = 100] [excludeFromHistory = true] [requireCompleteRestore = false] | – | Puts the text on the clipboard, sends Ctrl+V to what has the focus, and restores everything that was on the clipboard. **`true` does not prove that the text arrived, and `false` does not prove that nothing was pasted:** read the field before a second try. **Has limits.** |
| [`PasteTextToWindow`](docs/clipboardutils/Documentation/Paste.md#pastetexttowindow) | text, windowHandle [postPasteDelayMilliseconds = 100] [excludeFromHistory = true] [requireCompleteRestore = false] | – | The same, but sends nothing unless the window you name is in front and the clipboard still holds the text. **`true` does not prove that the text arrived, and `false` does not prove that nothing was pasted:** read the field before a second try. **Has limits.** |
| [`GetClipboardText`](docs/clipboardutils/Documentation/Paste.md#getclipboardtext) | – | text, textAvailable | Reads the clipboard's text. An empty clipboard is a success with `textAvailable` false. **Has limits.** |
| [`SetClipboardText`](docs/clipboardutils/Documentation/Paste.md#setclipboardtext) | text [excludeFromHistory = false] | – | Replaces the clipboard with the text alone. Optionally keeps it out of clipboard history. **Has limits.** |
| [`ClearClipboard`](docs/clipboardutils/Documentation/Paste.md#clearclipboard) | – | – | Empties the clipboard. |

### ClipboardUtils: Formats and change detection

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetClipboardSequenceNumber`](docs/clipboardutils/Documentation/Waiting.md#getclipboardsequencenumber) | – | sequenceNumber | The clipboard's sequence number, which changes whenever its contents change. Read it before a step that changes the clipboard. |
| [`GetFormatsJson`](docs/clipboardutils/Documentation/Waiting.md#getformatsjson) | – | formatsJson | The formats on the clipboard, in order, as JSON. Does not ask the clipboard's owner to produce any data. **Has limits.** |
| [`IsFormatAvailable`](docs/clipboardutils/Documentation/Waiting.md#isformatavailable) | formatName | available | **`true` means that the answer is in `available`; `false` means that the name was not valid.** Whether the format is on the clipboard is `available` only when `true`. **Has limits.** |
| [`WaitForClipboardChange`](docs/clipboardutils/Documentation/Waiting.md#waitforclipboardchange) | timeoutMs, pollIntervalMs | timedOut | Waits for the clipboard to change, measured from the call. **`false` with `timedOut` set and no `message` means that the time ran out.** **Has limits.** |
| [`WaitForClipboardChangeSince`](docs/clipboardutils/Documentation/Waiting.md#waitforclipboardchangesince) | sequenceNumber, timeoutMs, pollIntervalMs | timedOut | Waits until the sequence number differs from one read earlier, so a change made before the wait began is not missed. **`false` with `timedOut` set and no `message` means that the time ran out.** **Has limits.** |
| [`WaitForClipboardFormat`](docs/clipboardutils/Documentation/Waiting.md#waitforclipboardformat) | formatName, timeoutMs, pollIntervalMs | timedOut | Waits until a format (`CF_HDROP`, `DIB`, `HTML Format`...) is on the clipboard; returns at once when it already is. **`false` with `timedOut` set and no `message` means that the time ran out.** **Has limits.** |

### ClipboardUtils: File lists

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetFileDropListJson`](docs/clipboardutils/Documentation/FileLists.md#getfiledroplistjson-getfiledroplisttext) | – | pathsJson, count, effect | The files on the clipboard as a JSON array, with the copy/move effect. No file list is a success with count 0. Paths come from another program: check them. **Has limits.** |
| [`GetFileDropListText`](docs/clipboardutils/Documentation/FileLists.md#getfiledroplistjson-getfiledroplisttext) | – | paths, count, effect | The same, one path per line. Returns `false` when a path has a line break in it. Paths come from another program: check them. **Has limits.** |
| [`SetFileDropList`](docs/clipboardutils/Documentation/FileLists.md#setfiledroplist-setfiledroplistjson) | paths, effect [requireExisting = true] | – | Puts a list of files (one full path per line) on the clipboard for a copy or move paste, like Explorer's Copy or Cut. **Has limits.** |
| [`SetFileDropListJson`](docs/clipboardutils/Documentation/FileLists.md#setfiledroplist-setfiledroplistjson) | pathsJson, effect [requireExisting = true] | – | The same, from a JSON array of paths. **Has limits.** |

### ClipboardUtils: History

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`StartClipboardHistory`](docs/clipboardutils/Documentation/History.md#startclipboardhistory) | maxItems [mode = ClipboardHistoryMode.TextOnly] [pollIntervalMs = 250] [captureCurrent = false] | – | Starts recording every new copy from a background thread, keeping the last `maxItems`. A history holds what was copied, also passwords. **Has limits.** |
| [`StopClipboardHistory`](docs/clipboardutils/Documentation/History.md#stopclipboardhistory) | – | – | Stops recording. The items are kept. **Has limits.** |
| [`GetClipboardHistoryCount`](docs/clipboardutils/Documentation/History.md#getclipboardhistorycount) | – | count | How many items are kept. |
| [`GetClipboardHistoryStatusJson`](docs/clipboardutils/Documentation/History.md#getclipboardhistorystatusjson) | – | statusJson | Whether it is running, its settings, and counts (recorded, skipped, failed, last error). |
| [`GetClipboardHistoryJson`](docs/clipboardutils/Documentation/History.md#getclipboardhistoryjson) | maxEntries [includeText = false] | historyJson | Lists the newest items as JSON, item 0 first. Text is left out unless asked for, and is then shortened. **Has limits.** |
| [`GetClipboardHistoryText`](docs/clipboardutils/Documentation/History.md#getclipboardhistorytext) | index | text, textAvailable | The text of one item. **Has limits.** |
| [`FindClipboardHistoryIndex`](docs/clipboardutils/Documentation/History.md#findclipboardhistoryindex) | searchText [matchCase = false] [startIndex = 0] | index | The index of the newest item whose text or file paths contain the text (-1 if none). **Has limits.** |
| [`SearchClipboardHistoryJson`](docs/clipboardutils/Documentation/History.md#searchclipboardhistoryjson) | searchText [matchCase = false] [maxEntries = 50] [includeText = false] | historyJson | Lists every matching item as JSON, each with its index. **Has limits.** |
| [`RestoreClipboardHistoryItem`](docs/clipboardutils/Documentation/History.md#restoreclipboardhistoryitem) | index [requireCompleteRestore = false] | – | Puts an item back on the clipboard (complete in `AllFormats` mode unless a format could not be copied; optionally refuses such an item). Not recorded again. **Has limits.** |
| [`DiscardClipboardHistoryItem`](docs/clipboardutils/Documentation/History.md#discardclipboardhistoryitem) | index | – | Removes one item, overwriting the bytes it kept (its text and file paths are dropped, not overwritten). **Has limits.** |
| [`ClearClipboardHistory`](docs/clipboardutils/Documentation/History.md#clearclipboardhistory) | – | – | Removes every item. **Has limits.** |

## CommandLineUtils

Runs other programs and shell commands, also with admin rights, and gets their exit code and their output.

**Namespace:** `CommandLineAutomation` | **Assembly:** `CommandLineAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/commandlineutils/README.md) · [Examples and limits](docs/commandlineutils/Documentation/README.md)

`true` means that the program ran, not that it worked. After a timeout, the exit code means nothing. `timeoutMs` = -1 waits without end.

**Jump to:** [Run](#commandlineutils-run) · [Elevated](#commandlineutils-elevated) · [Fire and Forget](#commandlineutils-fire-and-forget)

### CommandLineUtils: Run

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Run`](docs/commandlineutils/Documentation/Run.md#run-runflat) | fileName [arguments = null] [workingDirectory = null] [timeoutMs = -1] [environmentVariables = null] [outputEncoding = null] | result | Runs a program without a shell, waits until it ends, and gives its exit code and output in one object. Give the full path. **`true` means that the program ran, not that it worked:** look at `TimedOut`, then at `ExitCode`. **Has limits.** |
| [`RunFlat`](docs/commandlineutils/Documentation/Run.md#run-runflat) | fileName [arguments = null] [workingDirectory = null] [timeoutMs = -1] [environmentVariablesText = null] [outputEncodingName = null] | exitCode, standardOutput, standardError, timedOut, outputTruncated | The same, with a separate output for each value, and text in place of objects. **`true` means that the program ran, not that it worked:** look at `timedOut`, then at `exitCode`. **Has limits.** |
| [`RunShellCommand`](docs/commandlineutils/Documentation/Run.md#runshellcommand-runshellcommandflat) | command [allowedPrograms = null] [workingDirectory = null] [timeoutMs = -1] [environmentVariables = null] [outputEncoding = null] | result | Runs a command through cmd.exe and waits until it ends. For pipes, redirection, shell built-ins and batch files. **Never pass text from outside into it:** use `Run`. **`true` means that the command ran, not that it worked:** look at `TimedOut`, then at `ExitCode`. **Has limits.** |
| [`RunShellCommandFlat`](docs/commandlineutils/Documentation/Run.md#runshellcommand-runshellcommandflat) | command [allowedProgramsCsv = null] [workingDirectory = null] [timeoutMs = -1] [environmentVariablesText = null] [outputEncodingName = null] | exitCode, standardOutput, standardError, timedOut, outputTruncated | The same, with a separate output for each value, and text in place of objects. **Never pass text from outside into it:** use `RunFlat`. **`true` means that the command ran, not that it worked:** look at `timedOut`, then at `exitCode`. **Has limits.** |

### CommandLineUtils: Elevated

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`RunElevated`](docs/commandlineutils/Documentation/Elevated.md#runelevated) | fileName [arguments = null] [workingDirectory = null] [timeoutMs = -1] | exitCode, timedOut | Runs a program with admin rights and waits until it ends. Windows can ask the user for consent first. It cannot give the output. **`true` means that the program ran, not that it worked:** look at `timedOut`, then at `exitCode`. **`true` can have text in `message`:** after a timeout, if your program has no admin rights itself, the processes that the program started keep running with admin rights. **The arguments of a batch file are not checked.** **Has limits.** |

### CommandLineUtils: Fire and Forget

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`StartFireAndForget`](docs/commandlineutils/Documentation/FireAndForget.md#startfireandforget-startfireandforgetwithenvironment) | fileName [arguments = null] [workingDirectory = null] [environmentVariables = null] | processId | Starts a program and does not wait for it. Give the full path. **`true` means only that the program was started:** you cannot check on it afterwards. **Has limits.** |
| [`StartFireAndForgetWithEnvironment`](docs/commandlineutils/Documentation/FireAndForget.md#startfireandforget-startfireandforgetwithenvironment) | fileName [arguments = null] [workingDirectory = null] [environmentVariablesText = null] | processId | The same, with the environment variables as text. **`true` means only that the program was started:** you cannot check on it afterwards. **Has limits.** |

## DataContractUtils

Provides an instance-local, typed, named data contract for phased RPA workflows: definitions are initialized and sealed before runtime updates can occur.

**Namespace:** `DataContractAutomation` | **Assembly:** `DataContractAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/datacontractutils/README.md) · [Examples and limits](docs/datacontractutils/Documentation/README.md)

**While an initialization is open, the contract is not ready.** The methods under Set, Get, Reset and Validation, and `Contains` and `GetSnapshotJson`, then return `false`, also for a contract that was ready before.

**Jump to:** [Properties](#datacontractutils-properties) · [Initialization](#datacontractutils-initialization) · [Set](#datacontractutils-set) · [Get](#datacontractutils-get) · [Query](#datacontractutils-query) · [Reset](#datacontractutils-reset) · [Validation](#datacontractutils-validation)

### DataContractUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`MaximumItems`](docs/datacontractutils/Documentation/Properties.md#maximumitems) | number | can be set | The largest number of items: 1 to 1,000,000, 10,000 when not set. **Can throw:** setting it after initialization has started or after `Dispose`, or to a number outside the range, stops the automation. Set it before `Initialize`. **Has limits.** |
| [`CaseSensitiveNames`](docs/datacontractutils/Documentation/Properties.md#casesensitivenames) | true/false | can be set | Tells if `Total` and `total` are two different items. `false` when not set. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. **Has limits.** |
| [`InitialItemsJson`](docs/datacontractutils/Documentation/Properties.md#initializationsource-initialitemsjson-initialitemsfilepath) | text | can be set | The definitions as JSON text, for `Initialize`. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. **Has limits.** |
| [`InitialItemsFilePath`](docs/datacontractutils/Documentation/Properties.md#initializationsource-initialitemsjson-initialitemsfilepath) | text | can be set | The path of a JSON file with the definitions, for `Initialize`. Use only a path that you trust. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. **Has limits.** |
| [`InitializationSource`](docs/datacontractutils/Documentation/Properties.md#initializationsource-initialitemsjson-initialitemsfilepath) | `DataContractInitializationSource` | can be set | Where `Initialize` finds the definitions: `None`, `DesignTimeJson` or `JsonFile`. **Can throw:** setting it after initialization has started or after `Dispose`, or to a value that is not in the enum, stops the automation. Set it before `Initialize`. **Has limits.** |
| [`MaximumInputCharacters`](docs/datacontractutils/Documentation/Properties.md#maximuminputcharacters) | number | can be set | The longest text, in characters, that is parsed: JSON, the definition file, and the text of a value that is not a `String`. 10,000,000 when not set or `0`; a negative number means no limit. It can change at any time. **Has limits.** |
| [`SealAfterInitialization`](docs/datacontractutils/Documentation/Properties.md#sealafterinitialization) | true/false | can be set | Tells if `Initialize` makes the contract ready immediately. `true` when not set. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. **Has limits.** |

### DataContractUtils: Initialization

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Initialize`](docs/datacontractutils/Documentation/Initialization.md#initialize) | – | loadedCount | Loads the definitions from the JSON text or the file in the properties, and makes the contract ready. It works only one time. **Has limits.** |
| [`BeginInitialization`](docs/datacontractutils/Documentation/Initialization.md#begininitialization) | clearExisting | – | Opens an initialization, with no items or with a copy of the active ones. **From then on the contract is not ready**, until you complete or cancel it. **Has limits.** |
| [`SetTypedValue`](docs/datacontractutils/Documentation/Initialization.md#settypedvalue) | name, valueType, value | – | Defines one item with its type and value, while an initialization is open. **Has limits.** |
| [`LoadTypedJson`](docs/datacontractutils/Documentation/Initialization.md#loadtypedjson) | typedJson, conflictPolicy | addedCount, replacedCount, skippedCount | Defines items from JSON with the name, type and flags of each one. All or nothing. **Has limits.** |
| [`LoadJsonObject`](docs/datacontractutils/Documentation/Initialization.md#loadjsonobject) | jsonObject, conflictPolicy | addedCount, replacedCount, skippedCount | Defines items from a JSON object, and finds the types from the values. All or nothing. **Has limits.** |
| [`LoadDataTable`](docs/datacontractutils/Documentation/Initialization.md#loaddatatable-loaddatatablemapped) | table, conflictPolicy | addedCount, replacedCount, skippedCount | Defines one item for each row of a table with the columns Name, Type and Value, and optional flag columns. A misspelled flag column is ignored. **Has limits.** |
| [`LoadDataTableMapped`](docs/datacontractutils/Documentation/Initialization.md#loaddatatable-loaddatatablemapped) | table, nameColumn, typeColumn, valueColumn, mustHaveValueColumn, readOnlyColumn, writeOnceColumn, sensitiveColumn, conflictPolicy | addedCount, replacedCount, skippedCount | The same for a table with other column names. A flag column that you name must exist. **Has limits.** |
| [`CompleteInitialization`](docs/datacontractutils/Documentation/Initialization.md#completeinitialization) | – | itemCount | Makes the new items active, all at the same time, and makes the contract ready. **Has limits.** |
| [`CancelInitialization`](docs/datacontractutils/Documentation/Initialization.md#cancelinitialization) | – | discardedCount | Discards the new items, and goes back to the last active contract. **Has limits.** |
| [`PopulateInitialItemsJsonTemplate`](docs/datacontractutils/Documentation/Initialization.md#populateinitialitemsjsontemplate) | – | – | Fills `InitialItemsJson` with one row to edit, and selects `DesignTimeJson`. It replaces what is there. For design time. **Has limits.** |

### DataContractUtils: Set

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetValue`](docs/datacontractutils/Documentation/Set.md#setvalue) | name, value | – | Sets an item of any type from text. The text must fit the type of the item. **Has limits.** |
| [`SetString`](docs/datacontractutils/Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) | name, value | – | Sets a `String` item. **Has limits.** |
| [`SetBoolean`](docs/datacontractutils/Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) | name, value | – | Sets a `Boolean` item. **Has limits.** |
| [`SetInt32`](docs/datacontractutils/Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) | name, value | – | Sets an `Int32` item. **Has limits.** |
| [`SetInt64`](docs/datacontractutils/Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) | name, value | – | Sets an `Int64` item. **Has limits.** |
| [`SetDecimal`](docs/datacontractutils/Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) | name, value | – | Sets a `Decimal` item. **Has limits.** |
| [`SetDouble`](docs/datacontractutils/Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) | name, value | – | Sets a `Double` item. The number must be finite. **Has limits.** |
| [`SetDateTime`](docs/datacontractutils/Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) | name, value | – | Sets a `DateTime` item. **Has limits.** |
| [`SetJson`](docs/datacontractutils/Documentation/Set.md#setjson) | name, valueJson | – | Checks JSON text, and stores it in a `Json` item. **Has limits.** |
| [`SetNull`](docs/datacontractutils/Documentation/Set.md#setnull) | name | – | Removes the value of an item. The item keeps its type. **Has limits.** |
| [`SetFromJsonObject`](docs/datacontractutils/Documentation/Set.md#setfromjsonobject) | valuesJson, unknownNamePolicy | updatedCount, skippedCount | Sets several items from one JSON object. All or nothing. **Has limits.** |
| [`SetFromDataRow`](docs/datacontractutils/Documentation/Set.md#setfromdatarow) | table, rowIndex, unknownNamePolicy | updatedCount, skippedCount | Sets several items from one row of a table, by the names of the columns. All or nothing. **Has limits.** |

### DataContractUtils: Get

A missing name is a normal result: `true`, with `found` = `false`. The getters return sensitive values as they are: do not write them to a log.

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetValue`](docs/datacontractutils/Documentation/Get.md#trygetvalue) | name | found, valueType, value | Reads an item of any type as text, and tells its type. **Has limits.** |
| [`TryGetString`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, value | Reads a `String` item. **Has limits.** |
| [`TryGetBoolean`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, value | Reads a `Boolean` item. `false` when it has no value. **Has limits.** |
| [`TryGetInt32`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, value | Reads an `Int32` item. 0 when it has no value. **Has limits.** |
| [`TryGetInt64`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, value | Reads an `Int64` item. 0 when it has no value. **Has limits.** |
| [`TryGetDecimal`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, value | Reads a `Decimal` item. 0 when it has no value. **Has limits.** |
| [`TryGetDouble`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, value | Reads a `Double` item. 0 when it has no value. **Has limits.** |
| [`TryGetDateTime`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, value | Reads a `DateTime` item. The earliest date when it has no value. **Has limits.** |
| [`TryGetJson`](docs/datacontractutils/Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson) | name | found, valueJson | Reads a `Json` item as JSON text. **Has limits.** |

### DataContractUtils: Query

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Contains`](docs/datacontractutils/Documentation/Query.md#contains) | name | exists | Tells if an item is defined. **Has limits.** |
| [`GetState`](docs/datacontractutils/Documentation/Query.md#getstate) | – | dataContractState, itemCount | Tells in which phase the contract is, and how many active items it has. It works also while an initialization is open. **Has limits.** |
| [`GetSnapshotJson`](docs/datacontractutils/Documentation/Query.md#getsnapshotjson) | – | snapshotJson | Gives all items with types, flags and values as JSON, for diagnosis. Only the values of items with the flag `sensitive` are hidden. **Has limits.** |

### DataContractUtils: Reset

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ResetValues`](docs/datacontractutils/Documentation/Reset.md#resetvalues) | – | resetCount | Gives every item that is not read-only its default value again. Write-once items can then be set again. **Has limits.** |

### DataContractUtils: Validation

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ValidateRequiredValuesPresent`](docs/datacontractutils/Documentation/Validation.md#validaterequiredvaluespresent) | – | ready, missingCount, missingNamesJson | Checks if every item with the flag `mustHaveValue` has a value. **`true` means only that the check ran, also when values are missing:** the answer is in `ready`. **Has limits.** |

## DialogUtils

Finds and dismisses native dialogs (message boxes, common dialogs) by button text or control ID via `BM_CLICK` — no cursor movement required, and it works even if the dialog is behind other windows. It also fills dialogs in: text boxes, check boxes, radio buttons, drop-downs, and Open/Save As file dialogs; those were verified with the dialog in front, not behind other windows.

**Namespace:** `DialogAutomation` | **Assembly:** `DialogAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/dialogutils/README.md) · [Examples and limits](docs/dialogutils/Documentation/README.md)

13 of the 21 methods have **no message**: their row says what they return. The ones that set something confirm by reading the control back, so `true` is stronger than "a message was sent".

**Any program can show a window with the title that you look for.** Pass `processId` where the method has it, and read the limits before you put a password or other private text in a dialog, or click a button that matters.

**Jump to:** [Find & Click](#dialogutils-find--click) · [Read Text](#dialogutils-read-text) · [Set Values](#dialogutils-set-values) · [File Dialogs](#dialogutils-file-dialogs) · [Discover & Highlight](#dialogutils-discover--highlight) · [Wait-for-Dialog Polling](#dialogutils-wait-for-dialog-polling)

### DialogUtils: Find & Click

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`FindDialog`](docs/dialogutils/Documentation/FindAndClick.md#finddialog-findalldialogs) | titlePattern, exactMatch [processId = 0] | hDialog, canDismiss, returns `true` when found, **no message** | Finds the first visible top-level dialog whose title matches, and says whether it has a native `Button` that the click methods can target. Hidden windows are skipped. **Has limits.** |
| [`FindAllDialogs`](docs/dialogutils/Documentation/FindAndClick.md#finddialog-findalldialogs) | titlePattern [exactMatch = true] [processId = 0] | returns every matching handle, **no message** | The same matching as `FindDialog`, for every match: use it when more than one window could match. **Has limits.** |
| [`CanDismissDialog`](docs/dialogutils/Documentation/FindAndClick.md#candismissdialog) | hDialog | returns `true` when it has a native `Button`, **no message** | Tells whether a dialog has at least one native `Button` control that the click methods can target. |
| [`FindButtonByText`](docs/dialogutils/Documentation/FindAndClick.md#findbuttonbytext) | hDialog, buttonText [exactMatch = true] | hButton, returns `true` when found, **no message** | Finds a control of the class `Button` by its visible text, ignoring case and the `&` access-key mnemonic. **Has limits.** |
| [`FindButtonById`](docs/dialogutils/Documentation/FindAndClick.md#findbuttonbyid) | hDialog, controlId | hButton, returns `true` when found, **no message** | Finds a direct child by its control ID. **Finds any control with this ID, not only buttons.** |
| [`ClickButton`](docs/dialogutils/Documentation/FindAndClick.md#clickbutton) | hButton [waitForEnabledMs = 500] [pollIntervalMs = 25] | returns `true` when the click was sent, **no message** | Invokes a button by sending it `BM_CLICK`, after it and its dialog became enabled. **`true` means that the click was sent, not that the program reacted.** **Has limits.** |
| [`ClickDialogButtonById`](docs/dialogutils/Documentation/FindAndClick.md#clickdialogbuttonbyid) | hDialog, controlId [waitForEnabledMs = 500] [pollIntervalMs = 25] | wasEnabled, returns `true` when found, **no message** | Invokes a button by its control ID. **`true` means found: `wasEnabled` says if it was clicked.** **Has limits.** |
| [`ClickDialogButtonByText`](docs/dialogutils/Documentation/FindAndClick.md#clickdialogbuttonbytext) | hDialog, buttonText [exactMatch = true] [waitForEnabledMs = 500] [pollIntervalMs = 25] | wasEnabled | Finds a button by its visible text and invokes it once: a push button goes before a check box or radio button, and a group box last. **`true` means found: `wasEnabled` says if it was clicked.** **Has limits.** |

### DialogUtils: Read Text

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetDialogText`](docs/dialogutils/Documentation/ReadText.md#getdialogtext) | hDialog | returns the message text, or empty, **no message** | Gets a dialog's message body: the text of the first non-empty `Static` child control. **Has limits.** |
| [`GetControlText`](docs/dialogutils/Documentation/ReadText.md#getcontroltext) | hControl | returns the text of the control, **no message** | Gets any control's text — buttons, labels, edit fields, drop-downs, title bars — also in another program. **Has limits.** |

### DialogUtils: Set Values

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetControlText`](docs/dialogutils/Documentation/SetValues.md#setcontroltext) | hControl, text | – | Sets a control's text (a text box, or the editable part of a drop-down) and reads it back to confirm. **For a standard password box of another program, only the length is checked.** **Has limits.** |
| [`TryGetControlCheckState`](docs/dialogutils/Documentation/SetValues.md#trygetcontrolcheckstate) | hControl | state | Reports whether a check box or radio button is checked. **Has limits.** |
| [`SetControlChecked`](docs/dialogutils/Documentation/SetValues.md#setcontrolchecked) | hControl, isChecked | – | Checks or unchecks a check box, or selects a radio button, clicking only if needed, and confirms the result. **Has limits.** |
| [`SelectComboItem`](docs/dialogutils/Documentation/SetValues.md#selectcomboitem) | hCombo, itemText [exactMatch = true] | – | Selects a drop-down item by its text and tells the dialog. When nothing matches, `message` lists the items. **Has limits.** |

### DialogUtils: File Dialogs

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetFileDialogPath`](docs/dialogutils/Documentation/FileDialogs.md#setfiledialogpath) | hDialog, path | – | Types a path into an Open/Save As dialog's File name box without confirming it. **Has limits.** |
| [`SelectFileDialogFileType`](docs/dialogutils/Documentation/FileDialogs.md#selectfiledialogfiletype) | hDialog, fileTypeText [exactMatch = true] | – | Chooses an entry in the dialog's file-type list, and tells the dialog. **Has limits.** |
| [`SubmitFileDialog`](docs/dialogutils/Documentation/FileDialogs.md#submitfiledialog) | hDialog, path [closeTimeoutMs = 5000] | – | Types the path, clicks Open/Save, and waits for the dialog to close. **`true` means that the dialog closed, not that a file was saved.** **Has limits.** |

### DialogUtils: Discover & Highlight

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ListDialogControls`](docs/dialogutils/Documentation/ReadText.md#listdialogcontrols) | hDialog | returns the controls as a list, **no message** | Lists every control on a dialog — including nested controls — with its ID, text and window class. Password boxes are listed without their text. **Has limits.** |
| [`HighlightControl`](docs/dialogutils/Documentation/ReadText.md#highlightcontrol) | hControl, color [flashes = 3] [flashMs = 200] [lineWidth = 3] | returns `true` when it was highlighted, **no message** | Flashes an inverting rectangle around a control, and blocks the calling thread for that time. **Has limits.** |

### DialogUtils: Wait-for-Dialog Polling

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForDialog`](docs/dialogutils/Documentation/WaitForDialog.md#waitfordialog) | titlePattern, timeoutMs, pollIntervalMs, exactMatch [processId = 0] | hWnd, returns `true` when it appeared in time, **no message** | Looks again and again for a visible top-level dialog whose title matches, until it appears or the time is over. **Has limits.** |
| [`WaitForDialogToClose`](docs/dialogutils/Documentation/WaitForDialog.md#waitfordialogtoclose) | hWnd, timeoutMs, pollIntervalMs | returns `true` when the dialog closed in time, **no message** | Looks again and again until a dialog handle is no longer valid, or the time is over. **Has limits.** |

## EventLogUtils

Reads, waits for, writes and exports entries of the Windows Event Log on this computer. It is not for window messages and input events: that is `WinEventUtils`.

**Namespace:** `EventLogAutomation` | **Assembly:** `EventLogAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/eventlogutils/README.md) · [Examples and limits](docs/eventlogutils/Documentation/README.md)

**`true` with text in `message` means that some entries could not be read or checked.** This is so for the Query and Wait methods and for `QueryExportedLog`.

**A source name does not prove who wrote an entry:** another program can use the same name. Do not let it be the only check before an important step.

The filters `sourceFilter`, `levelFilter`, `eventIdFilter`, `messageContains` and `sinceIso8601` work the same in each method: [How the filters work](docs/eventlogutils/Documentation/Query.md#how-the-filters-work).

**Jump to:** [Discovery](#eventlogutils-discovery) · [Query](#eventlogutils-query) · [Write](#eventlogutils-write) · [Wait](#eventlogutils-wait) · [Export](#eventlogutils-export)

### EventLogUtils: Discovery

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ListLogNames`](docs/eventlogutils/Documentation/Discovery.md#listlognames-listlognamesdelimited) | – | returns the names as a list, **no message** | Gives the names of all event logs of this computer. **An empty list always means a failure:** `TryListLogNames` says why. **Has limits.** |
| [`ListLogNamesDelimited`](docs/eventlogutils/Documentation/Discovery.md#listlognames-listlognamesdelimited) | [delimiter = ","] | returns the names as one text, **no message** | The same as one text, for designers without a `List<string>` proxy. **An empty text always means a failure:** `TryListLogNames` says why. **Has limits.** |
| [`TryListLogNames`](docs/eventlogutils/Documentation/Discovery.md#trylistlognames) | delimiter | logNames | Gives the names as one text, or `false` with the reason. An empty `delimiter` gives a comma. |
| [`DoesLogExistSimple`](docs/eventlogutils/Documentation/Discovery.md#doeslogexistsimple-doeslogexist) | logName | – | Tells if a log exists: `true` means yes. **`false` has a `message` also when the check worked**, so it can mean "it is not there" or "could not check". **Has limits.** |
| [`DoesLogExist`](docs/eventlogutils/Documentation/Discovery.md#doeslogexistsimple-doeslogexist) | logName | querySucceeded | The same. **After `false`, only `querySucceeded` tells "it is not there" (`true`) from "could not check" (`false`):** `message` has text for both. **Has limits.** |
| [`DoesSourceExistSimple`](docs/eventlogutils/Documentation/Discovery.md#doessourceexistsimple-doessourceexist) | sourceName | – | Tells if an event source is registered: `true` means yes. **`false` has a `message` also when the check worked**, so it can mean "it is not there" or "could not check". **Has limits.** |
| [`DoesSourceExist`](docs/eventlogutils/Documentation/Discovery.md#doessourceexistsimple-doessourceexist) | sourceName | querySucceeded | The same. **After `false`, only `querySucceeded` tells "it is not there" (`true`) from "could not check" (`false`):** `message` has text for both. Without administrator rights a missing source gives `querySucceeded` = `false`. **Has limits.** |
| [`TryGetLogNameForSource`](docs/eventlogutils/Documentation/Discovery.md#trygetlognameforsource) | sourceName | logName | Finds the log that a registered source writes to. `false` means that the source is not registered, or that the answer is not known: `message` says which. **Has limits.** |
| [`CreateEventSource`](docs/eventlogutils/Documentation/Discovery.md#createeventsource-createeventsourcesimple) | sourceName, logName | alreadyExisted | Registers a new event source, and creates the log if needed. Needs administrator rights. `true` also when the source was already registered to this log. A source cannot move to another log. **Has limits.** |
| [`CreateEventSourceSimple`](docs/eventlogutils/Documentation/Discovery.md#createeventsource-createeventsourcesimple) | sourceName, logName | – | The same, without `alreadyExisted`. Needs administrator rights. **Has limits.** |

### EventLogUtils: Query

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetMostRecentEntry`](docs/eventlogutils/Documentation/Query.md#trygetmostrecententry) | logName, sourceFilter, levelFilter, eventIdFilter, messageContains, sinceIso8601 | timeCreatedIso8601, eventId, level, source, entryMessage | Finds the newest entry that matches the filters. **`false` without a `message` means no match. `false` with a `message` means that the answer is not known.** `true` with text in `message`: newer entries could not be read or checked. **Has limits.** |
| [`CountMatchingEntries`](docs/eventlogutils/Documentation/Query.md#countmatchingentries) | logName, sourceFilter, levelFilter, eventIdFilter, messageContains, sinceIso8601 | count | Counts the entries that match the filters. It reads every match. No match is `true` with `count` = 0. **`true` with text in `message`: some entries could not be read or checked, and are not in `count`.** **Has limits.** |
| [`QueryByXPath`](docs/eventlogutils/Documentation/Query.md#querybyxpath) | logName, xpath, maxCount | json | Reads the entries that match an XPath filter as JSON, newest first. For what the other filters cannot do. No match is `true` with an empty array. **`true` with text in `message`: some entries could not be read, and are not in the JSON.** **Has limits.** |
| [`QueryRecentEntriesJson`](docs/eventlogutils/Documentation/Query.md#queryrecententriesjson) | logName, sourceFilter, levelFilter, eventIdFilter, messageContains, sinceIso8601, maxCount | json | Reads the entries that match the filters as JSON, newest first. The main method to read more than one entry. No match is `true` with an empty array. **`true` with text in `message`: some entries could not be read or checked, and are not in the JSON.** **Has limits.** |
| [`DumpRecentEntriesJson`](docs/eventlogutils/Documentation/Query.md#dumprecententriesjson) | logName, count | json | Reads the last entries of a log as JSON, without a filter, newest first. An empty log is `true` with an empty array. **`true` with text in `message`: some entries could not be read, and are not in the JSON.** **Has limits.** |

### EventLogUtils: Write

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WriteEntry`](docs/eventlogutils/Documentation/Write.md#writeentry-writeentrysimple) | sourceName, message, level, eventId | errorMessage, returns `true` when the entry was written, **no message** | Writes an entry with a level and an event ID. The source must exist: see `CreateEventSource`. The input `message` is the text of the entry, and `errorMessage` has the reason of a failure. **`true` with text in `errorMessage`: written, but the text was cut or changed.** **Has limits.** |
| [`WriteEntrySimple`](docs/eventlogutils/Documentation/Write.md#writeentry-writeentrysimple) | sourceName, message | errorMessage, returns `true` when the entry was written, **no message** | The same, with the level `Informational` and the event ID 0. `errorMessage` has the reason of a failure. **`true` with text in `errorMessage`: written, but the text was cut or changed.** **Has limits.** |

### EventLogUtils: Wait

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForEntry`](docs/eventlogutils/Documentation/Wait.md#waitforentry-waitforentrysimple) | logName, sourceFilter, levelFilter, eventIdFilter, messageContains, timeoutMs, pollIntervalMs | timedOut, timeCreatedIso8601, eventId, entryMessage | Waits until a new entry matches the filters. Only entries that are written after the call started count. **`false` also when the time is over: `timedOut` tells that from an error.** `true` with text in `message`: some entries could not be read or checked. **Has limits.** |
| [`WaitForEntrySimple`](docs/eventlogutils/Documentation/Wait.md#waitforentry-waitforentrysimple) | logName, sourceFilter, levelFilter, eventIdFilter, messageContains, timeoutMs, pollIntervalMs | – | The same, without `timedOut` and the entry. **`false` is a timeout or an error, and you cannot always tell which:** `message` can have text after a timeout too. `true` with text in `message`: some entries could not be read or checked. **Has limits.** |

### EventLogUtils: Export

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ExportFilteredLog`](docs/eventlogutils/Documentation/Export.md#exportfilteredlog) | logName, xpath, exportFilePath | – | Saves the entries that match an XPath filter in a new `.evtx` file. An existing file is never replaced. The file can hold personal data and secrets. **Has limits.** |
| [`QueryExportedLog`](docs/eventlogutils/Documentation/Export.md#queryexportedlog) | evtxFilePath, xpath, maxCount | json | Reads the entries of an exported `.evtx` file as JSON, **the oldest first**: `maxCount` = 100 gives the oldest 100. No match is `true` with an empty array. **`true` with text in `message`: some entries could not be read, and are not in the JSON.** **Has limits.** |

## FileWatchUtils

Works with files that other programs make: waits for them, watches folders, moves, replaces and claims files, compares them, and reads their data.

**Namespace:** `FileWatchAutomation` | **Assembly:** `FileWatchAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/filewatchutils/README.md) · [Examples and limits](docs/filewatchutils/Documentation/README.md)

**A wait also returns `false` when the time is over.** `message` is then empty, and `timedOut` is `true` where the method has it.

**Another program can change a file between a check and your next step.** Only `ClaimFile` is made to close that gap.

**Jump to:** [Events](#filewatchutils-events) · [Wait — Existence & Change](#filewatchutils-wait--existence--change) · [Wait — Stability](#filewatchutils-wait--stability-flagship) · [Wait — Lock](#filewatchutils-wait--lock) · [Wait — Directory Pattern](#filewatchutils-wait--directory-pattern) · [Watch](#filewatchutils-watch) · [Watch - Background](#filewatchutils-watch---background-non-blocking) · [Actions](#filewatchutils-actions) · [Hash](#filewatchutils-hash) · [Metadata](#filewatchutils-metadata)

### FileWatchUtils: Events

Events come only while a watch of `StartWatching` runs, and **never on the thread that called it**.

| Event | When | Data that it carries |
|---|---|---|
| [`Created`](docs/filewatchutils/Documentation/Events.md#created) | A file or a folder was created. The file is possibly not complete yet. On a background thread. **Has limits.** | FullPath, Kind |
| [`Changed`](docs/filewatchutils/Documentation/Events.md#changed) | The content, an attribute or a time of a file or a folder changed. On a background thread. **Has limits.** | FullPath, Kind |
| [`Deleted`](docs/filewatchutils/Documentation/Events.md#deleted) | A file or a folder was deleted. On a background thread. **Has limits.** | FullPath, Kind |
| [`Renamed`](docs/filewatchutils/Documentation/Events.md#renamed) | A file or a folder got another name. On a background thread. **Has limits.** | FullPath, OldFullPath |
| [`WatchError`](docs/filewatchutils/Documentation/Events.md#watcherror) | The watch itself failed, **and has already stopped**. Never for an error in your own handler. On a background thread. **Has limits.** | Message |

### FileWatchUtils: Wait — Existence & Change

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForFileToExist`](docs/filewatchutils/Documentation/Wait.md#waitforfiletoexist-waitforfiletoexistsimple) | path, timeoutMs, pollIntervalMs | timedOut | Waits until a file appears. It can still be incomplete. **`false` also when the time is over: `timedOut` tells that from an error.** **Has limits.** |
| [`WaitForFileToExistSimple`](docs/filewatchutils/Documentation/Wait.md#waitforfiletoexist-waitforfiletoexistsimple) | path, timeoutMs, pollIntervalMs | – | The same, without `timedOut`. **`false` also when the time is over: `message` is then empty.** **Has limits.** |
| [`WaitForFileToBeDeleted`](docs/filewatchutils/Documentation/Wait.md#waitforfiletobedeleted-waitforfiletobedeletedsimple) | path, timeoutMs, pollIntervalMs | timedOut | Waits until there is no file at the path. `true` also when it was never there. **`false` also when the time is over: `timedOut` tells that from an error.** **Has limits.** |
| [`WaitForFileToBeDeletedSimple`](docs/filewatchutils/Documentation/Wait.md#waitforfiletobedeleted-waitforfiletobedeletedsimple) | path, timeoutMs, pollIntervalMs | – | The same, without `timedOut`. **`false` also when the time is over: `message` is then empty.** **Has limits.** |
| [`WaitForFileToChange`](docs/filewatchutils/Documentation/Wait.md#waitforfiletochange-waitforfiletochangesimple) | path, timeoutMs, pollIntervalMs | timedOut | Waits until the size or the last-write time of an existing file is different from the moment of the call. `true` also when the file is deleted. **`false` also when the time is over: `timedOut` tells that from an error.** **Has limits.** |
| [`WaitForFileToChangeSimple`](docs/filewatchutils/Documentation/Wait.md#waitforfiletochange-waitforfiletochangesimple) | path, timeoutMs, pollIntervalMs | – | The same, without `timedOut`. **`false` also when the time is over: `message` is then empty.** **Has limits.** |

### FileWatchUtils: Wait — Stability (flagship)

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForFileStable`](docs/filewatchutils/Documentation/Wait.md#waitforfilestable-waitforfilestablesimple) | path, stableDurationMs, timeoutMs, pollIntervalMs | timedOut | Waits until the size and the last-write time of an existing file did not change for `stableDurationMs`: use it before you open an export. A writer that pauses for longer looks stable too. **`false` also when the time is over: `timedOut` tells that from an error.** **Has limits.** |
| [`WaitForFileStableSimple`](docs/filewatchutils/Documentation/Wait.md#waitforfilestable-waitforfilestablesimple) | path, stableDurationMs, timeoutMs, pollIntervalMs | – | The same, without `timedOut`. **`false` also when the time is over: `message` is then empty.** **Has limits.** |

### FileWatchUtils: Wait — Lock

**"Not locked" does not mean that the file is complete.** To find out if the writer is ready, use `WaitForFileStable`.

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsFileLockedSimple`](docs/filewatchutils/Documentation/Wait.md#isfilelockedsimple-isfilelocked) | path | – | Tells if a file is locked now: **`true` means locked.** **`false` has a `message` also when the check worked**, so it can mean "not locked" or "could not check". **Has limits.** |
| [`IsFileLocked`](docs/filewatchutils/Documentation/Wait.md#isfilelockedsimple-isfilelocked) | path | querySucceeded | The same: **`true` means locked.** **After `false`, only `querySucceeded` tells "not locked" (`true`) from "could not check" (`false`):** `message` has text for both. **Has limits.** |
| [`WaitForFileUnlocked`](docs/filewatchutils/Documentation/Wait.md#waitforfileunlocked-waitforfileunlockedsimple) | path, timeoutMs, pollIntervalMs | timedOut | Waits until an existing file is not locked: `true` means not locked. **`false` also when the time is over: `timedOut` tells that from an error.** **Has limits.** |
| [`WaitForFileUnlockedSimple`](docs/filewatchutils/Documentation/Wait.md#waitforfileunlocked-waitforfileunlockedsimple) | path, timeoutMs, pollIntervalMs | – | The same, without `timedOut`. **`false` also when the time is over: `message` is then empty.** **Has limits.** |

### FileWatchUtils: Wait — Directory Pattern

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForFileMatchingPattern`](docs/filewatchutils/Documentation/Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple) | directoryPath, searchPattern, includeSubdirectories, timeoutMs, pollIntervalMs | matchedFilePath, timedOut | Waits until a folder has a file that matches a pattern, and gives the first match. **`false` also when the time is over: `timedOut` tells that from an error.** **Has limits.** |
| [`WaitForFileMatchingPatternSimple`](docs/filewatchutils/Documentation/Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple) | directoryPath, searchPattern, includeSubdirectories, timeoutMs, pollIntervalMs | matchedFilePath | The same, without `timedOut`. **`false` also when the time is over: `message` is then empty.** **Has limits.** |

### FileWatchUtils: Watch

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WatchForChange`](docs/filewatchutils/Documentation/Watch.md#watchforchange-watchforchangesimple) | directoryPath, filter, changeKindsFilter, includeSubdirectories, timeoutMs | changedPath, detectedKind, timedOut | Waits until something in a folder is created, renamed, changed or deleted. Windows reports it, so there is no polling. Only changes during the call count. **`false` also when the time is over: `timedOut` tells that from an error.** **Has limits.** |
| [`WatchForChangeSimple`](docs/filewatchutils/Documentation/Watch.md#watchforchange-watchforchangesimple) | directoryPath, filter, changeKindsFilter, includeSubdirectories, timeoutMs | changedPath, detectedKind | The same, without `timedOut`. **`false` also when the time is over: `message` is then empty.** **Has limits.** |

### FileWatchUtils: Watch - Background (non-blocking)

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`StartWatching`](docs/filewatchutils/Documentation/Watch.md#startwatching) | directoryPath, filter, includeSubdirectories | – | Starts to watch a folder in the background, and returns at once. Changes come as [events](#filewatchutils-events). Fails when a watch already runs. **Has limits.** |
| [`StopWatching`](docs/filewatchutils/Documentation/Watch.md#stopwatching) | – | – | Stops the watch in the background. Fails when no watch runs. **Has limits.** |
| [`IsWatching`](docs/filewatchutils/Documentation/Watch.md#iswatching) | – | returns `true` while a watch runs, **no message** | Tells if a watch in the background runs now. |

### FileWatchUtils: Actions

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`AtomicMoveFile`](docs/filewatchutils/Documentation/Actions.md#atomicmovefile) | sourcePath, destinationPath, overwrite | – | Moves a file, and replaces an existing one if you want. One step only when both paths are on the same volume. **Has limits.** |
| [`ReplaceFile`](docs/filewatchutils/Documentation/Actions.md#replacefile) | sourcePath, destinationPath, backupPath | – | Replaces the content of an existing file with another file, with a backup if you want. The destination must exist. Works only on Windows. **Has limits.** |
| [`ClaimFile`](docs/filewatchutils/Documentation/Actions.md#claimfile) | sourcePath, inProgressDirectoryPath | claimedPath | Takes a work file for one robot alone: copies it to an in-progress folder under a lock, then deletes the original. Safe with several robots. Refuses a source that is a link. **`false` with `claimedPath` set: the copy is complete, but the original is still there.** **Has limits.** |

### FileWatchUtils: Hash

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ComputeFileHashSha256`](docs/filewatchutils/Documentation/Hash.md#computefilehashsha256) | path | hashHex | Gives the SHA-256 hash of a file, as hexadecimal text in lower case. |
| [`ComputeFileHash`](docs/filewatchutils/Documentation/Hash.md#computefilehash) | path, algorithmName | hashHex | The same with `SHA256`, `SHA1`, `MD5`, `SHA384` or `SHA512`, for older systems. MD5 and SHA1 are for compatibility only, not for security decisions. **Has limits.** |
| [`AreFilesIdenticalByHash`](docs/filewatchutils/Documentation/Hash.md#arefilesidenticalbyhash) | pathA, pathB | identical | Compares two files by their SHA-256 hashes. **`true` means that the check worked:** `identical` has the answer. **Has limits.** |

### FileWatchUtils: Metadata

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetFileMetadata`](docs/filewatchutils/Documentation/Metadata.md#trygetfilemetadata) | path | sizeBytes, lastWriteUtcIso8601, createdUtcIso8601 | Gives the size and the times of a file as separate values. |
| [`GetFileMetadataJson`](docs/filewatchutils/Documentation/Metadata.md#getfilemetadatajson) | path | json | Gives the data of a file or a folder as a JSON object, also `IsDirectory` and `Extension`. |
| [`GetDirectoryListingJson`](docs/filewatchutils/Documentation/Metadata.md#getdirectorylistingjson) | directoryPath, searchPattern, includeSubdirectories | json | Lists the files of a folder that match a pattern, as a JSON array. **More than 100,000 files: `false`, with the first 100,000 in `json`.** `true` can also miss files: a subfolder that cannot be read is skipped. **Has limits.** |

## InterruptUtils

Watches for known popups on its own background threads and dismisses them while the automation is busy, for example during a long wait. Describe each popup with a rule (title, message text, owning process, plus the button to click), `Start`, and carry on; outcomes are reported through events and a queryable log.

**Namespace:** `InterruptAutomation` | **Assembly:** `InterruptAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/interruptutils/README.md) · [Examples and limits](docs/interruptutils/Documentation/README.md)

**The other program decides what matches.** Any program in the session can show a popup with the text that your rule looks for, and the rule then presses its button. Read [Security: what a rule can press](docs/interruptutils/README.md#security-what-a-rule-can-press) before you write a rule.

**Jump to:** [Events](#interruptutils-events) · [Rules](#interruptutils-rules) · [Lifecycle](#interruptutils-lifecycle) · [Results](#interruptutils-results)

### InterruptUtils: Events

Every event is raised in the background, on a worker thread, and **never on the automation's thread**. One error comes on another background thread: see `InterruptError`. To read the same information without an event, use the methods under [Results](#interruptutils-results).

| Event | When | Data that it carries |
|---|---|---|
| [`PopupDismissed`](docs/interruptutils/Documentation/Events.md#popupdismissed) | A popup was dismissed by a rule: it is gone. On a worker thread. **Has limits.** | RuleName, Title, MessageText, ProcessName, ProcessId, ButtonClicked, Attempts, TimestampUtc, Detail |
| [`PopupDismissFailed`](docs/interruptutils/Documentation/Events.md#popupdismissfailed) | A popup matched a rule but could not be dismissed. `Detail` says why. On a worker thread. **Has limits.** | RuleName, Title, MessageText, ProcessName, ProcessId, ButtonClicked, Attempts, TimestampUtc, Detail |
| [`PopupDetected`](docs/interruptutils/Documentation/Events.md#popupdetected) | A popup matching a watch-only rule appeared. It is not touched. On a worker thread. **Has limits.** | RuleName, Title, MessageText, ProcessName, ProcessId, ButtonClicked, Attempts, TimestampUtc, Detail |
| [`InterruptError`](docs/interruptutils/Documentation/Events.md#interrupterror) | The handler has a problem, such as a rule that stopped itself because it dismissed too many popups, or a watch that another program stopped. On a worker thread; for a stopped watch, on another background thread. **Has limits.** | RuleName, Message, TimestampUtc |

### InterruptUtils: Rules

At least one of `titleContains`, `messageContains` and `processName` is required. Every one that you set must match, and the first rule that matches wins.

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`AddDismissRuleByText`](docs/interruptutils/Documentation/Rules.md#adddismissrulebytext) | ruleName, titleContains, messageContains, processName, buttonText [exactButtonText = true] [className = null] | – | Dismisses a matching popup by clicking the button with this text. Ignores case and the `&` access-key marker. **Has limits.** |
| [`AddDismissRuleById`](docs/interruptutils/Documentation/Rules.md#adddismissrulebyid) | ruleName, titleContains, messageContains, processName, button [className = null] | – | Dismisses a matching popup by clicking a standard button (OK, Cancel, Yes, ...) by control ID, in any language. **Has limits.** |
| [`AddCloseWindowRule`](docs/interruptutils/Documentation/Rules.md#addclosewindowrule) | ruleName, titleContains, messageContains, processName [className = null] | – | Dismisses a matching popup by closing its window, for a popup with no button to click. **Has limits.** |
| [`AddWatchOnlyRule`](docs/interruptutils/Documentation/Rules.md#addwatchonlyrule) | ruleName, titleContains, messageContains, processName [className = null] | – | Only reports a matching popup (event and log). Never touches it. **Has limits.** |
| [`RemoveRule`](docs/interruptutils/Documentation/Rules.md#removerule) | ruleName | – | Removes a rule and its dismissal count. Waits for a dismissal under way, and starts no new one after it returns, but a click already issued can still take effect. **Has limits.** |
| [`ClearRules`](docs/interruptutils/Documentation/Rules.md#clearrules) | – | – | Removes every rule and its dismissal count. The log is kept. Waits for a dismissal under way, and starts no new one after it returns, but a click already issued can still take effect. **Has limits.** |
| [`SetRuleEnabled`](docs/interruptutils/Documentation/Rules.md#setruleenabled) | ruleName, enabled | – | Turns a rule off or on. Off: waits for a dismissal under way, and starts no new one after it returns, but a click already issued can still take effect. On: also clears the stop of a rule that stopped itself, looks again at popups already open, and retries ones it had given up on. **Has limits.** |
| [`ListRulesJson`](docs/interruptutils/Documentation/Rules.md#listrulesjson) | – | rulesJson | Lists the rules as JSON, with their state, whether each has stopped itself, and its dismissal count. |

### InterruptUtils: Lifecycle

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Start`](docs/interruptutils/Documentation/Lifecycle.md#start) | [sweepIntervalMs = 1000] [maxAttempts = 3] [maxDismissalsPerMinute = 20] | – | Starts watching on background threads. Returns once the window-event hooks are installed (normally milliseconds, at most 5 s). Stops any other instance that still runs, and first waits up to about 5 s for it. **Has limits.** |
| [`Stop`](docs/interruptutils/Documentation/Lifecycle.md#stop) | – | – | Stops watching. Rules, counts and the log are kept. **Has limits.** |
| [`IsRunning`](docs/interruptutils/Documentation/Lifecycle.md#isrunning) | – | returns `true` while watching, **no message** | Tells if the handler is watching. Another program can stop the watch. **Has limits.** |
| [`Pause`](docs/interruptutils/Documentation/Lifecycle.md#pause) | – | – | Stops the handler from touching popups until `Resume`, without stopping the watch. Waits for a dismissal under way, and starts no new one after it returns, but a click already issued can still take effect. **Has limits.** |
| [`Resume`](docs/interruptutils/Documentation/Lifecycle.md#resume) | – | – | Lets the handler dismiss popups again after `Pause`, also those that appeared meanwhile and are still open. |

### InterruptUtils: Results

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetDismissalCount`](docs/interruptutils/Documentation/Results.md#getdismissalcount) | ruleName | count | Gives how many popups a rule has dismissed. **Has limits.** |
| [`GetTotalDismissals`](docs/interruptutils/Documentation/Results.md#gettotaldismissals) | – | total | Gives how many popups all rules have dismissed together. **Has limits.** |
| [`HasUnresolvedPopup`](docs/interruptutils/Documentation/Results.md#hasunresolvedpopup) | – | hasUnresolvedPopup | Tells if a popup that a dismiss rule matched is still open: being retried, or given up on. **Has limits.** |
| [`GetLastEventJson`](docs/interruptutils/Documentation/Results.md#getlasteventjson) | – | eventJson | Gives the most recent log entry as JSON, or `{}` when there is none. **Has limits.** |
| [`GetLogJson`](docs/interruptutils/Documentation/Results.md#getlogjson) | maxEntries | logJson | Gives the most recent log entries as a JSON array, the oldest first. The log keeps the last 500. **Has limits.** |
| [`ClearLog`](docs/interruptutils/Documentation/Results.md#clearlog) | – | – | Empties the log. Dismissal counts are kept. |

## JsonUtils

Reads, updates, validates, and transforms JSON via real JSONPath, as a full replacement for the native `Json` component's dot-notation-only path support.

**Namespace:** `JsonAutomation` | **Assembly:** `JsonAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/jsonutils/README.md) · [Examples and limits](docs/jsonutils/Documentation/README.md)

**`true` from `TryDiffJson` does not mean "equal".** Check `areEqual`. **Never take `typeName` in `TryDeserializeObject` from data**, and **do not build a JSONPath from data that you do not trust**.

**Jump to:** [Properties](#jsonutils-properties) · [Core](#jsonutils-core) · [Validation](#jsonutils-validation) · [Get](#jsonutils-get) · [Query](#jsonutils-query) · [Array](#jsonutils-array) · [Format](#jsonutils-format) · [Merge](#jsonutils-merge) · [Compare](#jsonutils-compare) · [Convert](#jsonutils-convert)

### JsonUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`MaximumInputCharacters`](docs/jsonutils/Documentation/Properties.md#maximuminputcharacters-maximumresultcount-maximumoutputcharacters) | number | can be set | Longest JSON or XML text, fragment, or new value that a method reads. Default 10,000,000; `0` means the default, a negative number means no limit. **Has limits.** |
| [`MaximumResultCount`](docs/jsonutils/Documentation/Properties.md#maximuminputcharacters-maximumresultcount-maximumoutputcharacters) | number | can be set | Most matches, paths, differences, or filtered elements that one method returns. Default 100,000; `0` means the default, a negative number means no limit. **Has limits.** |
| [`MaximumOutputCharacters`](docs/jsonutils/Documentation/Properties.md#maximuminputcharacters-maximumresultcount-maximumoutputcharacters) | number | can be set | Longest text that a method returns. Default 50,000,000; `0` means the default, a negative number means no limit. **Has limits.** |

### JsonUtils: Core

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryDeserializeObject`](docs/jsonutils/Documentation/Core.md#trydeserializeobject) | json, typeName | result | Deserializes a JSON string into an instance of the named .NET type. **The type name chooses the code that runs: never take `typeName` from data.** **Has limits.** |
| [`TrySerializeObject`](docs/jsonutils/Documentation/Core.md#tryserializeobject) | value | json | Serializes a .NET object to JSON text. **Has limits.** |
| [`TryGetValueFromJson`](docs/jsonutils/Documentation/Core.md#trygetvaluefromjson) | json, path | value | Extracts a single value at a JSONPath. Returns objects and arrays as indented JSON text, scalars as invariant-culture text, and JSON `null` as `null`. **Has limits.** |
| [`TrySetValueInJson`](docs/jsonutils/Documentation/Core.md#trysetvalueinjson) | json, path, value | updatedJson | Replaces a value at an existing JSONPath with a JSON string scalar. **Has limits.** |

### JsonUtils: Validation

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsValidJson`](docs/jsonutils/Documentation/Validation.md#isvalidjson) | json | – | Checks whether text is well-formed JSON (uses the same lenient parser as the other methods). **Has limits.** |

### JsonUtils: Get

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetStringValue`](docs/jsonutils/Documentation/Get.md#trygetstringvalue) | json, path | value | Extracts a scalar value at a JSONPath as a string; fails on objects and arrays. **Has limits.** |
| [`TryGetIntValue`](docs/jsonutils/Documentation/Get.md#trygetintvalue) | json, path | value | Extracts a value at a JSONPath as an `int`. Does not round fractional numbers. **Has limits.** |
| [`TryGetBoolValue`](docs/jsonutils/Documentation/Get.md#trygetboolvalue) | json, path | value | Extracts a value at a JSONPath as a `bool`. **Has limits.** |
| [`TryGetDoubleValue`](docs/jsonutils/Documentation/Get.md#trygetdoublevalue) | json, path | value | Extracts a finite value at a JSONPath as a `double`. **Has limits.** |
| [`TryGetDateTimeValue`](docs/jsonutils/Documentation/Get.md#trygetdatetimevalue) | json, path | value | Extracts a value at a JSONPath as a `DateTime`. **Has limits.** |

### JsonUtils: Query

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetValuesFromJson`](docs/jsonutils/Documentation/Query.md#trygetvaluesfromjson) | json, path, delimiter | delimitedValues | Extracts every value matching a wildcard or filter JSONPath and joins them with a delimiter. **Has limits.** |
| [`TryGetValueType`](docs/jsonutils/Documentation/Query.md#trygetvaluetype) | json, path | kind | Reports the `JsonValueKind` of the value at a JSONPath (`NotFound` on failure). **Has limits.** |
| [`TryFindPathsByName`](docs/jsonutils/Documentation/Query.md#tryfindpathsbyname) | json, name, delimiter | paths | Finds every path where a property with the exact given name exists, at any depth, joined with a delimiter. **Has limits.** |

### JsonUtils: Array

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryRemoveValueFromJson`](docs/jsonutils/Documentation/Array.md#tryremovevaluefromjson) | json, path | updatedJson | Removes an existing object property or array element at a JSONPath. **Has limits.** |
| [`TryGetArrayLength`](docs/jsonutils/Documentation/Array.md#trygetarraylength) | json, path | length | Reports the element count of an array at a JSONPath. **Has limits.** |
| [`TryAppendToJsonArray`](docs/jsonutils/Documentation/Array.md#tryappendtojsonarray) | json, path, valueJson | updatedJson | Appends a JSON-fragment element to an array at a JSONPath. **Has limits.** |
| [`TryFilterJsonArrayByField`](docs/jsonutils/Documentation/Array.md#tryfilterjsonarraybyfield) | json, path, fieldName, comparisonOperator, value | filteredJson | Filters an array of objects to elements whose field matches a comparison. Elements missing the field are excluded under every operator. **Has limits.** |
| [`TrySortJsonArrayByField`](docs/jsonutils/Documentation/Array.md#trysortjsonarraybyfield) | json, path, fieldName, ascending | sortedJson | Sorts an array of objects by a field's value. Elements missing the field are retained. **Has limits.** |

### JsonUtils: Format

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryPrettyPrintJson`](docs/jsonutils/Documentation/Format.md#tryprettyprintjson-tryminifyjson) | json | formattedJson | Reformats JSON text with indentation. **Has limits.** |
| [`TryMinifyJson`](docs/jsonutils/Documentation/Format.md#tryprettyprintjson-tryminifyjson) | json | minifiedJson | Reformats JSON text with all insignificant whitespace removed. **Has limits.** |

### JsonUtils: Merge

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryMergeJson`](docs/jsonutils/Documentation/Merge.md#trymergejson) | baseJson, overrideJson | mergedJson | Merges two JSON objects; `overrideJson` wins on scalar conflicts, arrays concatenate, nested objects merge recursively, and `null` does not clear an existing value. **Has limits.** |

### JsonUtils: Compare

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryDiffJson`](docs/jsonutils/Documentation/Compare.md#trydiffjson) | json1, json2, delimiter | areEqual, differingPaths | Compares two JSON documents and reports differing paths. **`true` does not mean "equal": check `areEqual`.** **Has limits.** |

### JsonUtils: Convert

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryConvertJsonToXml`](docs/jsonutils/Documentation/Convert.md#tryconvertjsontoxml) | json, rootElementName | xml | Converts JSON text to XML text wrapped in an explicit root element. Refuses `!DOCTYPE`, repeated property names, and more than 1,000 attributes per object. **Has limits.** |
| [`TryConvertXmlToJson`](docs/jsonutils/Documentation/Convert.md#tryconvertxmltojson) | xml | json | Converts XML text to JSON text. Rejects any XML containing a DOCTYPE declaration (DTD). **Has limits.** |

## KeyboardUtils

Presses keys, types text and pastes text. Also tells which keys are down and which keyboard layout a window uses.

**Namespace:** `KeyboardAutomation` | **Assembly:** `KeyboardAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/keyboardutils/README.md) · [Examples and limits](docs/keyboardutils/Documentation/README.md)

**`true` means that Windows accepted the input, not that the window reacted.** A program that runs as administrator ignores the keys, and Windows does not report that. When it matters, read the field back. More in [Notes & Caveats](docs/keyboardutils/README.md#notes--caveats).

A key is a `VirtualKey`, or another key number from 1 to 254. `windowHandle` and `hWnd` are the handle of a window, for example from `WindowUtils.FindWindowByTitle`.

**Jump to:** [Core Press/Hold/Combo](#keyboardutils-core-pressholdcombo) · [Text Typing](#keyboardutils-text-typing) · [Clipboard-Paste Fallback](#keyboardutils-clipboard-paste-fallback) · [State Query & Modifiers](#keyboardutils-state-query--modifiers)

### KeyboardUtils: Core Press/Hold/Combo

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`KeyDown`](docs/keyboardutils/Documentation/PressHoldCombo.md#keydown-keyup) | key | – | Presses a key and keeps it down. Always pair it with `KeyUp`, also when a later step fails. **Has limits.** |
| [`KeyUp`](docs/keyboardutils/Documentation/PressHoldCombo.md#keydown-keyup) | key | – | Releases a key that `KeyDown` pressed. |
| [`PressKey`](docs/keyboardutils/Documentation/PressHoldCombo.md#presskey) | key | – | Presses a key and releases it about 20 ms later. **Has limits.** |
| [`PressKeyWithModifiers`](docs/keyboardutils/Documentation/PressHoldCombo.md#presskeywithmodifiers) | key, modifiers | – | Presses a key while Control, Shift, Alt or the Windows key is held down. **Has limits.** |
| [`PressKeyCombo`](docs/keyboardutils/Documentation/PressHoldCombo.md#presskeycombo) | keys | – | Presses all keys down in order, then releases them in reverse order, such as Ctrl+Shift+Esc. **Has limits.** |
| [`HoldKey`](docs/keyboardutils/Documentation/PressHoldCombo.md#holdkey) | key, holdMilliseconds | – | Holds a key down for the given time, then releases it. The time has no upper limit. **Has limits.** |

### KeyboardUtils: Text Typing

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TypeText`](docs/keyboardutils/Documentation/TextTyping.md#typetext) | text [delayMilliseconds] | – | Types a text into the window that is in front, about 10 ms for each character unless you set it. Not for passwords: when another window comes to the front, the rest goes there. **Has limits.** |
| [`TypeTextToWindow`](docs/keyboardutils/Documentation/TextTyping.md#typetexttowindow) | text, windowHandle [delayMilliseconds = 10] | – | **Use this for passwords.** Types a text only while the given window is in front. Stops when another window comes to the front, or when Alt, Ctrl or the Windows key is held down. Refuses line breaks, tabs and other control characters. **Has limits.** |

### KeyboardUtils: Clipboard-Paste Fallback

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`PasteText`](docs/keyboardutils/Documentation/ClipboardPaste.md#pastetext) | text [postPasteDelayMilliseconds = 50] | – | Puts the text on the clipboard, sends Ctrl+V, then puts the old clipboard text back. **Destroys images and files on the clipboard**: they cannot be put back. **`true` can mean that nothing arrived**, such as while Alt or the Windows key is held down. Not for passwords: use `TypeTextToWindow`. **Has limits.** |

### KeyboardUtils: State Query & Modifiers

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsKeyDown`](docs/keyboardutils/Documentation/StateQuery.md#iskeydown) | key | returns `true` when down, **no message** | Returns `true` while the given key is held down. `false` also when Windows cannot tell. **Has limits.** |
| [`IsModifierDown`](docs/keyboardutils/Documentation/StateQuery.md#ismodifierdown) | modifier | returns `true` when all are down, **no message** | Returns `true` if every modifier key that you name is held down. `false` for `ModifierKeys.None`, and also when Windows cannot tell. **Has limits.** |
| [`GetActiveModifiers`](docs/keyboardutils/Documentation/StateQuery.md#getactivemodifiers) | – | returns the held modifier keys, **no message** | Returns which of Ctrl, Shift, Alt and the Windows key are held down, as flags. `None` also when Windows cannot tell. **Has limits.** |
| [`IsCapsLockOn`](docs/keyboardutils/Documentation/StateQuery.md#iscapslockon-isnumlockon-isscrolllockon) | – | returns `true` when on, **no message** | Returns `true` while Caps Lock is on, not while the key is being pressed. `false` also when the state could not be read. **Has limits.** |
| [`IsNumLockOn`](docs/keyboardutils/Documentation/StateQuery.md#iscapslockon-isnumlockon-isscrolllockon) | – | returns `true` when on, **no message** | Returns `true` while Num Lock is on. When it is off, the numeric keypad does not type digits. `false` also when the state could not be read. **Has limits.** |
| [`IsScrollLockOn`](docs/keyboardutils/Documentation/StateQuery.md#iscapslockon-isnumlockon-isscrolllockon) | – | returns `true` when on, **no message** | Returns `true` while Scroll Lock is on. The arrow keys then scroll the view in Excel. `false` also when the state could not be read. **Has limits.** |
| [`GetKeyboardLayout`](docs/keyboardutils/Documentation/StateQuery.md#getkeyboardlayout) | [hWnd = default] | layoutName, layoutId, languageTag | Gets the keyboard layout of the window in front, or of the given window: a name such as `US`, an ID such as `00000409`, and a language such as `en-US`. **Has limits.** |

## LocalQueueUtils

Provides a persistent, machine-local work queue for variable-count RPA sub-work without requiring a Pega collection proxy.

**Namespace:** `LocalQueueAutomation` | **Assembly:** `LocalQueueAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/localqueueutils/README.md) · [Examples and limits](docs/localqueueutils/Documentation/README.md)

**TryTakeNext, RecoverExpiredLeases, AddJson, AddFileReferences and ImportFiles can return `true` with text in `message` describing skipped work.**

**Jump to:** [Properties](#localqueueutils-properties) · [Setup](#localqueueutils-setup) · [Add](#localqueueutils-add) · [Process](#localqueueutils-process) · [Query](#localqueueutils-query) · [Recovery](#localqueueutils-recovery) · [Cleanup](#localqueueutils-cleanup)

### LocalQueueUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`MaximumImportFileBytes`](docs/localqueueutils/Documentation/Properties.md#maximumimportfilebytes) | number | can be set | Gets or sets the largest file, in bytes, that `ImportFiles` copies. `0` (the initial value) means the default of 1,073,741,824 (1 GiB); a negative number means no limit. **Has limits.** |
| [`MaximumImportFileCount`](docs/localqueueutils/Documentation/Properties.md#maximumimportfilecount) | number | can be set | Gets or sets the most files that one `ImportFiles` or `AddFileReferences` call may add. `0` (the initial value) means the default of 10,000; a negative number means no limit. **Has limits.** |
| [`MaximumPayloadCharacters`](docs/localqueueutils/Documentation/Properties.md#maximumpayloadcharacters) | number | can be set | Gets or sets the most characters of one payload (with its business key) or one result. `0` (the initial value) means the default of 4,000,000; a negative number means no limit. **Has limits.** |

### LocalQueueUtils: Setup

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`CreateQueue`](docs/localqueueutils/Documentation/Setup.md#createqueue) | queueName, lifetime, runId | queuePath, alreadyExisted | Creates/reopens a queue and acquires its exclusive process lock. Run queues require `runId`. **Has limits.** |
| [`OpenQueue`](docs/localqueueutils/Documentation/Setup.md#openqueue) | queuePath | – | Opens and exclusively locks an existing queue. **Has limits.** |
| [`ValidateQueue`](docs/localqueueutils/Documentation/Setup.md#validatequeue) | queuePath | reportJson | Validates a queue and returns a JSON report without locking it. **Has limits.** |

### LocalQueueUtils: Add

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`AddJson`](docs/localqueueutils/Documentation/AddingWork.md#addjson) | queuePath, payloadJson [businessKey = null] [priority = 50] [delaySeconds = 0] [maximumAttempts = 3] | itemId, duplicate | Adds one JSON value; an active duplicate business key returns the existing item. **`true` with text in `message` reports oversized files skipped during the business-key check.** **Has limits.** |
| [`AddJsonArray`](docs/localqueueutils/Documentation/AddingWork.md#addjsonarray) | queuePath, jsonArray [priority = 50] [delaySeconds = 0] [maximumAttempts = 3] | addedCount | Adds every array element as a separate work item. **Has limits.** |
| [`AddLines`](docs/localqueueutils/Documentation/AddingWork.md#addlines) | queuePath, text [priority = 50] [maximumAttempts = 3] | addedCount | Adds every non-empty line as a JSON-string work item. **Has limits.** |
| [`AddFileReferences`](docs/localqueueutils/Documentation/AddingWork.md#addfilereferences) | queuePath, sourceDirectory, searchPattern, recursive [priority = 50] [maximumAttempts = 3] | addedCount | Adds matching file paths without copying, moving, or owning them. **`true` with text in `message` names Windows entries skipped for a trailing dot or space.** **Has limits.** |
| [`ImportFiles`](docs/localqueueutils/Documentation/AddingWork.md#importfiles) | queuePath, sourceDirectory, searchPattern, recursive [priority = 50] [maximumAttempts = 3] | addedCount | Copies matching files into queue-owned storage and adds them as work. **`true` with text in `message` names Windows entries skipped for a trailing dot or space.** **Has limits.** |

### LocalQueueUtils: Process

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryTakeNext`](docs/localqueueutils/Documentation/Processing.md#trytakenext) | queuePath [leaseSeconds = 300] | itemAvailable, itemId, payloadJson, storedFilePath, attempt, leaseToken, leaseExpiresUtc | Leases the next item. Empty is successful with `itemAvailable` = `false`. **`true` with text in `message` names skipped oversized files, even when `itemAvailable` = `false`.** **Has limits.** |
| [`RenewLease`](docs/localqueueutils/Documentation/Processing.md#renewlease) | queuePath, itemId, leaseToken [leaseSeconds = 300] | leaseExpiresUtc | Extends a valid in-progress lease. **Has limits.** |
| [`CompleteItem`](docs/localqueueutils/Documentation/Processing.md#completeitem) | queuePath, itemId, leaseToken [resultJson = null] | – | Completes a leased item and optionally records result JSON. **Has limits.** |
| [`RetryItem`](docs/localqueueutils/Documentation/Processing.md#retryitem) | queuePath, itemId, leaseToken, errorMessage [delaySeconds = 0] | willRetry, rejected | Retries/delays failed work or rejects it after its attempt limit. **Has limits.** |
| [`RejectItem`](docs/localqueueutils/Documentation/Processing.md#rejectitem) | queuePath, itemId, leaseToken, reason | – | Immediately rejects a leased item with a reason. **Has limits.** |

### LocalQueueUtils: Query

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetCounts`](docs/localqueueutils/Documentation/Processing.md#getcounts) | queuePath | ready, delayed, inProgress, completed, rejected, corrupt | Returns scalar counts for every queue state. **Has limits.** |
| [`GetItem`](docs/localqueueutils/Documentation/Processing.md#getitem) | queuePath, itemId | found, state, itemJson | Returns one item's state and JSON metadata; not found is normal. **Has limits.** |

### LocalQueueUtils: Recovery

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`RecoverExpiredLeases`](docs/localqueueutils/Documentation/Processing.md#recoverexpiredleases) | queuePath | recoveredCount, rejectedCount | Recovers expired work, rejecting items whose attempts are exhausted. **`true` with text in `message` reports oversized files skipped during recovery.** **Has limits.** |
| [`RetryRejectedItem`](docs/localqueueutils/Documentation/Processing.md#retryrejecteditem) | queuePath, itemId, resetAttemptCount [delaySeconds = 0] | – | Returns rejected work to ready or delayed state. **Has limits.** |

### LocalQueueUtils: Cleanup

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`DeleteCompletedItems`](docs/localqueueutils/Documentation/Cleanup.md#deletecompleteditems) | queuePath, olderThanDays | removedCount | Deletes old completed metadata and associated imported files. **Has limits.** |
| [`DeleteRejectedItems`](docs/localqueueutils/Documentation/Cleanup.md#deleterejecteditems) | queuePath, olderThanDays | removedCount | Deletes old rejected metadata and associated imported files. **Has limits.** |
| [`DeleteQueueIfEmpty`](docs/localqueueutils/Documentation/Cleanup.md#deletequeueifempty) | queuePath | deleted | Deletes only a completely empty queue. **Has limits.** |
| [`DeleteQueue`](docs/localqueueutils/Documentation/Cleanup.md#deletequeue) | queuePath, confirmDeleteNonEmpty | deleted, deletedItemCount | Deletes the queue; non-empty deletion requires explicit confirmation. **Has limits.** |

## MouseUtils

Moves, clicks, drags and scrolls the mouse. Also changes how the cursor looks and where it can go.

**Namespace:** `MouseAutomation` | **Assembly:** `MouseAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/mouseutils/README.md) · [Examples and limits](docs/mouseutils/Documentation/README.md)

**`true` means that Windows accepted the input, not that the program got it.** Windows can drop a click on a program that runs as administrator. More in [Notes & Caveats](docs/mouseutils/README.md#notes--caveats).

All points are screen pixels, over all monitors. `hWnd` is the handle of a window, for example from `WindowUtils.FindWindowByTitle`.

**Jump to:** [Position](#mouseutils-position) · [Clicks](#mouseutils-clicks) · [Drag & Drop](#mouseutils-drag--drop) · [Wheel / Scrolling](#mouseutils-wheel--scrolling) · [Cursor Appearance / Visibility / Confinement](#mouseutils-cursor-appearance--visibility--confinement) · [Button State / Screen Info](#mouseutils-button-state--screen-info) · [Input Blocking (Attended Sessions)](#mouseutils-input-blocking-attended-sessions) · [Background Clicks (PostMessage)](#mouseutils-background-clicks-postmessage) · [Window-Relative Targeting](#mouseutils-window-relative-targeting) · [DPI / Physical Coordinates](#mouseutils-dpi--physical-coordinates) · [Cursor Highlight](#mouseutils-cursor-highlight) · [Human-like Movement](#mouseutils-human-like-movement) · [Verification & Synchronization](#mouseutils-verification--synchronization)

### MouseUtils: Position

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetX`](docs/mouseutils/Documentation/Position.md#getx-gety) | – | x | Gets the current X coordinate of the cursor. |
| [`GetY`](docs/mouseutils/Documentation/Position.md#getx-gety) | – | y | Gets the current Y coordinate of the cursor. |
| [`GetPositionAsPoint`](docs/mouseutils/Documentation/Position.md#getpositionaspoint-getposition) | – | position | Gets the current cursor position as a `System.Drawing.Point`. |
| [`GetPosition`](docs/mouseutils/Documentation/Position.md#getpositionaspoint-getposition) | – | x, y | Gets the current cursor position as two numbers. |
| [`MoveTo`](docs/mouseutils/Documentation/Position.md#moveto) | x, y | – | Instantly moves the cursor to the given screen coordinates. **Has limits.** |
| [`MoveBy`](docs/mouseutils/Documentation/Position.md#moveby) | deltaX, deltaY | – | Moves the cursor by the given offsets relative to its current position. **Has limits.** |
| [`SmoothMoveTo`](docs/mouseutils/Documentation/Position.md#smoothmoveto) | x, y [steps, delayMilliseconds] | – | Moves the cursor to the point in small steps (25 steps of 5 ms, unless you set them). **Has limits.** |
| [`JiggleMouse`](docs/mouseutils/Documentation/Position.md#jigglemouse) | [pixels = 1] | – | Moves the cursor a little and back, so that the screensaver does not start. |

### MouseUtils: Clicks

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Click`](docs/mouseutils/Documentation/Clicks.md#click) | button | – | Clicks the given button at the current cursor position. |
| [`ClickAt`](docs/mouseutils/Documentation/Clicks.md#clickat) | x, y, button | – | Moves the cursor to the coordinates and clicks the given button. |
| [`DoubleClick`](docs/mouseutils/Documentation/Clicks.md#doubleclick) | button | – | Double-clicks the given button at the current cursor position. |
| [`DoubleClickAt`](docs/mouseutils/Documentation/Clicks.md#doubleclickat) | x, y, button | – | Moves the cursor to the coordinates and double-clicks the given button. |
| [`LeftClick`](docs/mouseutils/Documentation/Clicks.md#leftclick-rightclick-middleclick) | – | – | Left-clicks at the current cursor position. |
| [`RightClick`](docs/mouseutils/Documentation/Clicks.md#leftclick-rightclick-middleclick) | – | – | Right-clicks at the current cursor position. |
| [`MiddleClick`](docs/mouseutils/Documentation/Clicks.md#leftclick-rightclick-middleclick) | – | – | Middle-clicks at the current cursor position. |
| [`LeftClickAt`](docs/mouseutils/Documentation/Clicks.md#leftclickat-rightclickat-middleclickat) | x, y | – | Left-clicks at the given screen coordinates. |
| [`RightClickAt`](docs/mouseutils/Documentation/Clicks.md#leftclickat-rightclickat-middleclickat) | x, y | – | Right-clicks at the given screen coordinates. |
| [`MiddleClickAt`](docs/mouseutils/Documentation/Clicks.md#leftclickat-rightclickat-middleclickat) | x, y | – | Middle-clicks at the given screen coordinates. |
| [`LeftDoubleClick`](docs/mouseutils/Documentation/Clicks.md#leftdoubleclick-rightdoubleclick-middledoubleclick) | – | – | Double left-clicks at the current cursor position. |
| [`RightDoubleClick`](docs/mouseutils/Documentation/Clicks.md#leftdoubleclick-rightdoubleclick-middledoubleclick) | – | – | Double right-clicks at the current cursor position. |
| [`MiddleDoubleClick`](docs/mouseutils/Documentation/Clicks.md#leftdoubleclick-rightdoubleclick-middledoubleclick) | – | – | Double middle-clicks at the current cursor position. |
| [`LeftDoubleClickAt`](docs/mouseutils/Documentation/Clicks.md#leftdoubleclickat-rightdoubleclickat-middledoubleclickat) | x, y | – | Double left-clicks at the given screen coordinates. |
| [`RightDoubleClickAt`](docs/mouseutils/Documentation/Clicks.md#leftdoubleclickat-rightdoubleclickat-middledoubleclickat) | x, y | – | Double right-clicks at the given screen coordinates. |
| [`MiddleDoubleClickAt`](docs/mouseutils/Documentation/Clicks.md#leftdoubleclickat-rightdoubleclickat-middledoubleclickat) | x, y | – | Double middle-clicks at the given screen coordinates. |
| [`MouseDown`](docs/mouseutils/Documentation/Clicks.md#mousedown-mouseup) | button | – | Presses the button and keeps it down. Always pair it with `MouseUp`. **Has limits.** |
| [`MouseUp`](docs/mouseutils/Documentation/Clicks.md#mousedown-mouseup) | button | – | Releases the given mouse button. |
| [`ClickAndHold`](docs/mouseutils/Documentation/Clicks.md#clickandhold) | button, holdMilliseconds | – | Holds the button down for the given time, then releases it. **Has limits.** |
| [`ClickWithModifiers`](docs/mouseutils/Documentation/Clicks.md#clickwithmodifiers) | button, modifiers | – | Clicks while Control, Shift or Alt is held down. **Has limits.** |
| [`ClickAndRestore`](docs/mouseutils/Documentation/Clicks.md#clickandrestore) | x, y, button | – | Clicks at the point, then puts the cursor back where it was. |
| [`ClickWithRetry`](docs/mouseutils/Documentation/Clicks.md#clickwithretry) | x, y, button, maxAttempts, retryDelayMilliseconds | – | Clicks at the point, and tries again when that fails, up to `maxAttempts` times. **Has limits.** |
| [`TripleClick`](docs/mouseutils/Documentation/Clicks.md#tripleclick) | button | – | Clicks three times at the current cursor position, to select a line or paragraph. |

### MouseUtils: Drag & Drop

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`DragAndDrop`](docs/mouseutils/Documentation/DragAndDrop.md#draganddrop) | startX, startY, endX, endY [steps, stepDelayMilliseconds] | – | Drags with the left button from start to end (30 steps of 10 ms, unless you set them). **Has limits.** |
| [`RubberBandSelect`](docs/mouseutils/Documentation/DragAndDrop.md#rubberbandselect) | startX, startY, endX, endY, modifiers [steps, stepDelayMilliseconds] | – | Drags a selection box while modifier keys are held down, for example Ctrl to add to a selection. **Has limits.** |
| [`DragAndHold`](docs/mouseutils/Documentation/DragAndDrop.md#dragandhold) | startX, startY, endX, endY, holdMilliseconds | – | Drags from start to end and holds there before it releases, for targets that open on hover. **Has limits.** |

### MouseUtils: Wheel / Scrolling

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Scroll`](docs/mouseutils/Documentation/Scrolling.md#scroll) | wheelDelta | – | Scrolls vertically. Positive scrolls up, negative scrolls down. 120 = one notch. |
| [`ScrollUp`](docs/mouseutils/Documentation/Scrolling.md#scrollup-scrolldown) | [notches] | – | Scrolls up one notch, or the given number of notches. |
| [`ScrollDown`](docs/mouseutils/Documentation/Scrolling.md#scrollup-scrolldown) | [notches] | – | Scrolls down one notch, or the given number of notches. |
| [`ScrollHorizontal`](docs/mouseutils/Documentation/Scrolling.md#scrollhorizontal) | wheelDelta | – | Scrolls horizontally. Positive scrolls right, negative scrolls left. |
| [`ScrollRight`](docs/mouseutils/Documentation/Scrolling.md#scrollright-scrollleft) | [notches] | – | Scrolls right one notch, or the given number of notches. |
| [`ScrollLeft`](docs/mouseutils/Documentation/Scrolling.md#scrollright-scrollleft) | [notches] | – | Scrolls left one notch, or the given number of notches. |
| [`ScrollAt`](docs/mouseutils/Documentation/Scrolling.md#scrollat-scrollhorizontalat) | x, y, wheelDelta | – | Scrolls up or down at the point, then puts the cursor back. |
| [`ScrollHorizontalAt`](docs/mouseutils/Documentation/Scrolling.md#scrollat-scrollhorizontalat) | x, y, wheelDelta | – | Scrolls left or right at the point, then puts the cursor back. |

### MouseUtils: Cursor Appearance / Visibility / Confinement

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetCursor`](docs/mouseutils/Documentation/CursorAppearance.md#setcursor) | cursor | – | Changes the normal arrow cursor to the given system cursor. Call `ResetSystemCursors` afterwards. **Has limits.** |
| [`ReplaceSystemCursor`](docs/mouseutils/Documentation/CursorAppearance.md#replacesystemcursor) | slotToReplace, newCursor | – | Replaces a specific system cursor slot with another standard system cursor. **Has limits.** |
| [`SetCursorFromFile`](docs/mouseutils/Documentation/CursorAppearance.md#setcursorfromfile) | slotToReplace, filePath | – | Loads a cursor from a `.cur`/`.ani` file into the given system cursor slot. **Has limits.** |
| [`ResetSystemCursors`](docs/mouseutils/Documentation/CursorAppearance.md#resetsystemcursors) | – | – | Restores all system cursors to the Windows defaults. |
| [`HideCursor`](docs/mouseutils/Documentation/CursorAppearance.md#hidecursor-showcursor-iscursorvisible) | – | returns nothing, **no message** | Hides the cursor. Counterbalanced by `ShowCursor`. **Has limits.** |
| [`ShowCursor`](docs/mouseutils/Documentation/CursorAppearance.md#hidecursor-showcursor-iscursorvisible) | – | returns nothing, **no message** | Shows the cursor again after `HideCursor`. **Has limits.** |
| [`IsCursorVisible`](docs/mouseutils/Documentation/CursorAppearance.md#hidecursor-showcursor-iscursorvisible) | – | returns `true` when visible, **no message** | Returns `false` if the cursor was hidden via this component's `HideCursor` method. |
| [`ClipCursor`](docs/mouseutils/Documentation/CursorAppearance.md#clipcursor) | left, top, right, bottom | – | Confines the cursor to the given screen rectangle until `ReleaseCursorClip` is called. **Has limits.** |
| [`ReleaseCursorClip`](docs/mouseutils/Documentation/CursorAppearance.md#releasecursorclip) | – | – | Removes cursor confinement set by `ClipCursor`. **Has limits.** |
| [`GetCursorClipAsRectangle`](docs/mouseutils/Documentation/CursorAppearance.md#getcursorclipasrectangle-getcursorclip) | – | clip | Gets the rectangle the cursor is currently confined to (full virtual screen when unclipped). |
| [`GetCursorClip`](docs/mouseutils/Documentation/CursorAppearance.md#getcursorclipasrectangle-getcursorclip) | – | left, top, width, height | Gets the rectangle that the cursor is confined to, as four numbers. |

### MouseUtils: Button State / Screen Info

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsLeftButtonDown`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#isleftbuttondown-isrightbuttondown-ismiddlebuttondown) | – | returns `true` when down, **no message** | Returns `true` while the left mouse button is held down. |
| [`IsRightButtonDown`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#isleftbuttondown-isrightbuttondown-ismiddlebuttondown) | – | returns `true` when down, **no message** | Returns `true` while the right mouse button is held down. |
| [`IsMiddleButtonDown`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#isleftbuttondown-isrightbuttondown-ismiddlebuttondown) | – | returns `true` when down, **no message** | Returns `true` while the middle mouse button is held down. |
| [`GetDoubleClickTimeMs`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#getdoubleclicktimems) | – | returns milliseconds, **no message** | Gets the system double-click time in milliseconds. |
| [`SetDoubleClickTimeMs`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#setdoubleclicktimems) | milliseconds | – | Sets the system double-click time in milliseconds (0 restores the 500 ms default; max 5000). |
| [`GetScreenWidth`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#getscreenwidth-getscreenheight) | – | returns pixels, **no message** | Gets the width of the primary screen in pixels. |
| [`GetScreenHeight`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#getscreenwidth-getscreenheight) | – | returns pixels, **no message** | Gets the height of the primary screen in pixels. |
| [`GetVirtualScreenBounds`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#getvirtualscreenbounds) | – | left, top, width, height, **no message** | Gets the bounding rectangle of the whole virtual screen (all monitors). |
| [`IsPointOnScreen`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#ispointonscreen) | x, y | returns `true` when on screen, **no message** | Returns `true` if the coordinates lie inside the virtual screen bounds. **Has limits.** |
| [`ClampToScreenX`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#clamptoscreenx-clamptoscreeny) | x | returns the new X, **no message** | Clamps an X coordinate into the virtual screen's horizontal range. **Has limits.** |
| [`ClampToScreenY`](docs/mouseutils/Documentation/ButtonStateAndScreenInfo.md#clamptoscreenx-clamptoscreeny) | y | returns the new Y, **no message** | Clamps a Y coordinate into the virtual screen's vertical range. **Has limits.** |

### MouseUtils: Input Blocking (Attended Sessions)

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`BlockUserInput`](docs/mouseutils/Documentation/InputBlocking.md#blockuserinput-unblockuserinput) | – | – | Blocks the real keyboard and mouse for all programs until `UnblockUserInput`. Injected input still works. **Has limits.** |
| [`UnblockUserInput`](docs/mouseutils/Documentation/InputBlocking.md#blockuserinput-unblockuserinput) | – | returns nothing, **no message** | Gives the keyboard and mouse back. Safe to call when nothing is blocked. **Has limits.** |

### MouseUtils: Background Clicks (PostMessage)

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ClickWindow`](docs/mouseutils/Documentation/BackgroundClicks.md#clickwindow) | hWnd, button | – | Posts a click to the center of a window handle without moving the cursor or stealing focus. **Has limits.** |
| [`ClickWindowAtPoint`](docs/mouseutils/Documentation/BackgroundClicks.md#clickwindowatpoint) | hWnd, screenX, screenY, button | – | Posts a click to a window at the given screen coordinates (converted to client coords). **Has limits.** |
| [`ClickWindowAtClientPoint`](docs/mouseutils/Documentation/BackgroundClicks.md#clickwindowatclientpoint) | hWnd, clientX, clientY, button | – | Posts a click to a window at client-area coordinates (Spy++ style). Supports all buttons. **Has limits.** |
| [`DoubleClickWindowAtClientPoint`](docs/mouseutils/Documentation/BackgroundClicks.md#doubleclickwindowatclientpoint) | hWnd, clientX, clientY | – | Posts a double-click sequence (DOWN/UP/DBLCLK/UP) to a window at client coordinates. **Has limits.** |

### MouseUtils: Window-Relative Targeting

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetWindowBoundsAsRectangle`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#getwindowboundsasrectangle-getwindowbounds) | hWnd | bounds | Gets the screen-space bounding rectangle of a window. |
| [`GetWindowBounds`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#getwindowboundsasrectangle-getwindowbounds) | hWnd | left, top, width, height | Gets the position and size of a window on the screen, as four numbers. |
| [`ClientPointToScreen`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#clientpointtoscreen) | hWnd, clientX, clientY | screenX, screenY | Converts a point in a window's client area to screen coordinates. |
| [`ScreenPointToClient`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#screenpointtoclient) | hWnd, screenX, screenY | clientX, clientY | Converts a screen coordinate to a point relative to a window's client area. |
| [`ClickAtClientPoint`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#clickatclientpoint) | hWnd, clientX, clientY, button | – | Moves the real cursor to a point inside the window and clicks there. Works where background clicks are ignored (WPF, Electron, Chromium). **Has limits.** |
| [`ClickAtRelativePosition`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#clickatrelativeposition) | hWnd, xFraction, yFraction, button | – | Clicks at a fraction of the window, such as 0.5 and 0.9, so that it still fits when the window has another size. **Has limits.** |
| [`GetWindowAtPoint`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#getwindowatpoint) | x, y | returns the window handle, **no message** | Gets the handle of the window at the given screen point (`WindowFromPoint`). |
| [`SafeClickAt`](docs/mouseutils/Documentation/WindowRelativeTargeting.md#safeclickat) | x, y, button, expectedWindowHandle | – | Clicks only if the expected window is under the point. **Has limits.** |

### MouseUtils: DPI / Physical Coordinates

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetPhysicalCursorX`](docs/mouseutils/Documentation/DpiAndPhysicalCoordinates.md#getphysicalcursorx-getphysicalcursory) | – | x | Gets the cursor X in physical pixels (unaffected by DPI scaling). |
| [`GetPhysicalCursorY`](docs/mouseutils/Documentation/DpiAndPhysicalCoordinates.md#getphysicalcursorx-getphysicalcursory) | – | y | Gets the cursor Y in physical pixels (unaffected by DPI scaling). |
| [`IsProcessDpiAware`](docs/mouseutils/Documentation/DpiAndPhysicalCoordinates.md#isprocessdpiaware) | – | returns `true` when DPI-aware, **no message** | Returns `true` if the process is DPI-aware (any level); `false` if DPI-unaware. |

### MouseUtils: Cursor Highlight

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`FlashCursorHighlight`](docs/mouseutils/Documentation/CursorHighlight.md#flashcursorhighlight) | [radius = 30] [flashes = 3] [flashMs = 200] [ringWidth = 3] [colorRef = 0x0000FF] | – | Flashes a ring around the cursor, for demos and recordings. **Has limits.** |

### MouseUtils: Human-like Movement

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`MoveMouseBezier`](docs/mouseutils/Documentation/HumanLikeMovement.md#movemousebezier) | x, y [durationMs = 500] | – | Moves the cursor to the point along a random curve, like a person does. **Has limits.** |
| [`BezierClickAt`](docs/mouseutils/Documentation/HumanLikeMovement.md#bezierclickat) | x, y, button [durationMs = 500] | – | Moves along a random curve to the point, then clicks. **Has limits.** |
| [`BezierDoubleClickAt`](docs/mouseutils/Documentation/HumanLikeMovement.md#bezierdoubleclickat) | x, y, button [durationMs = 500] | – | Moves along a random curve to the point, then double-clicks. **Has limits.** |
| [`BezierDragAndDrop`](docs/mouseutils/Documentation/HumanLikeMovement.md#bezierdraganddrop) | startX, startY, endX, endY [durationMs = 500] | – | Drags with the left button along a random curve. **Has limits.** |

### MouseUtils: Verification & Synchronization

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetPixelColor`](docs/mouseutils/Documentation/VerificationAndSynchronization.md#getpixelcolor) | x, y | color | Reads the color of one screen pixel, as a 0x00BBGGRR number. **Has limits.** |
| [`WaitForPixelColor`](docs/mouseutils/Documentation/VerificationAndSynchronization.md#waitforpixelcolor) | x, y, expectedColorRef, timeoutMs, pollIntervalMs | `false` = no match in time. If `message` has text, it is an error | Waits until a pixel has the expected color, or the time is over. **Has limits.** |
| [`WaitForPixelChange`](docs/mouseutils/Documentation/VerificationAndSynchronization.md#waitforpixelchange) | x, y, timeoutMs, pollIntervalMs | `false` = no change in time. If `message` has text, it is an error | Waits until a pixel gets another color, or the time is over. **Has limits.** |
| [`IsBusyCursorActive`](docs/mouseutils/Documentation/VerificationAndSynchronization.md#isbusycursoractive) | – | `false` = not busy. If `message` has text, it is an error | Tells if the cursor shows that Windows is busy. **Has limits.** |
| [`GetCurrentCursorType`](docs/mouseutils/Documentation/VerificationAndSynchronization.md#getcurrentcursortype) | – | cursorType | Tells which cursor is on the screen: arrow, hand, busy, `Hidden`, or `Unknown`. **Has limits.** |
| [`WaitForIdleCursor`](docs/mouseutils/Documentation/VerificationAndSynchronization.md#waitforidlecursor) | timeoutMs, pollIntervalMs | `false` = still busy. If `message` has text, it is an error | Waits until the busy cursor is gone, or the time is over. **Has limits.** |

## OcrUtils

Reads text from the screen or from a picture file with the OCR of Windows (`Windows.Media.Ocr`). It gives plain text, or text with the place of each line and word.

**Namespace:** `OcrAutomation` | **Assembly:** `OcrAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/ocrutils/README.md) · [Examples and limits](docs/ocrutils/Documentation/README.md)

**The result can contain names, account numbers and messages that are on the screen.** Read only the smallest region you need, and do not log the text or the JSON.

All places are screen pixels, over all monitors. `languageTag` is a tag such as `en-US`; without it, Windows uses the languages of the user's profile.

**Jump to:** [Region/Image to Plain Text](#ocrutils-regionimage-to-plain-text) · [Structured Results](#ocrutils-structured-results) · [Language](#ocrutils-language) · [Wait-for-Text Polling](#ocrutils-wait-for-text-polling)

### OcrUtils: Region/Image to Plain Text

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetTextFromRegion`](docs/ocrutils/Documentation/PlainText.md#gettextfromregion) | left, top, width, height [languageTag = null] | text | Reads the text in a region of the screen. **Has limits.** |
| [`GetTextFromImageFile`](docs/ocrutils/Documentation/PlainText.md#gettextfromimagefile) | filePath [languageTag = null] | text | Reads the text in a PNG, JPEG, BMP, GIF or TIFF file. Use only a path that you trust. **Has limits.** |

### OcrUtils: Structured Results

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetStructuredTextFromRegion`](docs/ocrutils/Documentation/StructuredResults.md#getstructuredtextfromregion-getstructuredtextfromregionasjson) | left, top, width, height [languageTag = null] | result | Reads a region of the screen, and gives its lines and words with their places as an `OcrResult`. **Has limits.** |
| [`GetStructuredTextFromRegionAsJson`](docs/ocrutils/Documentation/StructuredResults.md#getstructuredtextfromregion-getstructuredtextfromregionasjson) | left, top, width, height [languageTag = null] | json | Gives the same as a JSON text, for designers that cannot use an `OcrResult`. **Has limits.** |
| [`FindTextLocationAsRectangle`](docs/ocrutils/Documentation/StructuredResults.md#findtextlocationasrectangle-findtextlocation) | searchText, left, top, width, height | location | Finds a text in a region of the screen, and gives the place of the first match as a `Rectangle`. Upper and lower case are the same. **`false` with an empty `message` means "not found".** With text in `message`, the search failed. The match can be in another window. **Has limits.** |
| [`FindTextLocation`](docs/ocrutils/Documentation/StructuredResults.md#findtextlocationasrectangle-findtextlocation) | searchText, left, top, width, height | foundLeft, foundTop, foundWidth, foundHeight | The same, with the place as four numbers. **`false` with an empty `message` means "not found".** With text in `message`, the search failed. The match can be in another window. **Has limits.** |

### OcrUtils: Language

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetAvailableLanguages`](docs/ocrutils/Documentation/Language.md#getavailablelanguages) | – | returns the list of language tags, **no message** | Gives the tags of all installed OCR language packs. An empty list can also mean that Windows could not give the list: use `TryGetAvailableLanguages` to know which. **Has limits.** |
| [`TryGetAvailableLanguages`](docs/ocrutils/Documentation/Language.md#trygetavailablelanguages) | – | tags | Gives the same list, and returns `false` when Windows could not give it. |
| [`GetAvailableLanguagesDelimited`](docs/ocrutils/Documentation/Language.md#getavailablelanguagesdelimited) | [delimiter = ","] | tags | Gives the same tags as one text with a delimiter between them. **Has limits.** |

### OcrUtils: Wait-for-Text Polling

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForTextToAppearSimple`](docs/ocrutils/Documentation/WaitForText.md#waitfortexttoappearsimple-waitfortexttoappear) | left, top, width, height, expectedText, timeoutMs, pollIntervalMs | – | Reads a region of the screen again and again, until it contains the text or the time runs out. **`false` with an empty `message` means that the time ran out.** With text in `message`, the wait failed. **Has limits.** |
| [`WaitForTextToAppear`](docs/ocrutils/Documentation/WaitForText.md#waitfortexttoappearsimple-waitfortexttoappear) | left, top, width, height, expectedText, timeoutMs, pollIntervalMs | timedOut | The same, and `timedOut` says if the time ran out. **Has limits.** |

## ReconciliationUtils

Reconciles two JSON datasets or DataTables by business key and reports matches, differences, records missing on one side, duplicate keys and unusable rows, with exact decimal, text, Boolean, currency-gated money and explicit-format date and instant comparison and scalar results for routing.

**Namespace:** `ReconciliationAutomation` | **Assembly:** `ReconciliationAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/reconciliationutils/README.md) · [Examples and limits](docs/reconciliationutils/Documentation/README.md)

**An `exceptionCount` of 0 does not prove that anything was compared, and it is -1 when the run failed.** Before a robot releases a payment or closes a case, read [Before you trust a zero](docs/reconciliationutils/Documentation/ResultsAndCounts.md#before-you-trust-a-zero).

**Values come back as they were sent.** Encode them before you put them in HTML, and do not let a spreadsheet run them as a formula. More in [Notes & Caveats](docs/reconciliationutils/README.md#notes--caveats).

A pointer selects a field, such as `/invoiceNumber`, or a column of a DataTable. `nullPolicy` says if two nulls are equal. A `...Simple` method does not trim, is case-sensitive, has tolerance 0, and needs a value on both sides.

**Jump to:** [Definition](#reconciliationutils-definition) · [Run](#reconciliationutils-run) · [Results](#reconciliationutils-results)

### ReconciliationUtils: Definition

A method that changes the definition discards the results of the last run. Only `ConfigureOutputLimit` keeps them.

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ClearDefinition`](docs/reconciliationutils/Documentation/Definition.md#cleardefinition) | – | – | Goes back to no keys, no comparisons and the default limits. **Has limits.** |
| [`AddKeyMappingSimple`](docs/reconciliationutils/Documentation/Definition.md#addkeymappingsimple-addkeymapping) | name, leftPointer, rightPointer | – | Adds a field that identifies a record, matched exactly. **Has limits.** |
| [`AddKeyMapping`](docs/reconciliationutils/Documentation/Definition.md#addkeymappingsimple-addkeymapping) | name, leftPointer, rightPointer, trim, ignoreCase | – | Adds a field that identifies a record. You choose if spaces around it and casing matter. **Has limits.** |
| [`AddTextComparisonSimple`](docs/reconciliationutils/Documentation/Definition.md#addtextcomparisonsimple-addtextcomparison) | name, leftPointer, rightPointer | – | Compares a text field exactly. **Has limits.** |
| [`AddTextComparison`](docs/reconciliationutils/Documentation/Definition.md#addtextcomparisonsimple-addtextcomparison) | name, leftPointer, rightPointer, trim, ignoreCase, nullPolicy | – | Compares a text field. You choose if spaces around it, casing and nulls matter. **Has limits.** |
| [`AddDecimalComparisonSimple`](docs/reconciliationutils/Documentation/Definition.md#adddecimalcomparisonsimple-adddecimalcomparison) | name, leftPointer, rightPointer | – | Compares a number exactly. **Has limits.** |
| [`AddDecimalComparison`](docs/reconciliationutils/Documentation/Definition.md#adddecimalcomparisonsimple-adddecimalcomparison) | name, leftPointer, rightPointer, absoluteTolerance, nullPolicy | – | Compares a number with a tolerance, given as text such as `0.01`. **Has limits.** |
| [`AddBooleanComparisonSimple`](docs/reconciliationutils/Documentation/Definition.md#addbooleancomparisonsimple-addbooleancomparison) | name, leftPointer, rightPointer | – | Compares a true/false field. Both sides must be JSON `true` or `false`, not `yes`, 0 or 1. **Has limits.** |
| [`AddBooleanComparison`](docs/reconciliationutils/Documentation/Definition.md#addbooleancomparisonsimple-addbooleancomparison) | name, leftPointer, rightPointer, nullPolicy | – | The same, and you choose if two nulls are equal. **Has limits.** |
| [`AddMoneyComparisonSimple`](docs/reconciliationutils/Documentation/Definition.md#addmoneycomparisonsimple-addmoneycomparison) | name, leftPointer, rightPointer, leftCurrencyPointer, rightCurrencyPointer | – | Compares an amount and its currency exactly. Amounts in different currencies are never compared. **Has limits.** |
| [`AddMoneyComparison`](docs/reconciliationutils/Documentation/Definition.md#addmoneycomparisonsimple-addmoneycomparison) | name, leftPointer, rightPointer, leftCurrencyPointer, rightCurrencyPointer, absoluteTolerance, nullPolicy | – | Compares an amount with a tolerance, given as text such as `0.01`, and its currency. Amounts in different currencies are never compared. **Has limits.** |
| [`AddCalendarDateComparisonSimple`](docs/reconciliationutils/Documentation/Definition.md#addcalendardatecomparisonsimple-addcalendardatecomparison) | name, leftPointer, rightPointer, leftFormat, rightFormat | – | Compares a date without a time. Each side is text in its own format, such as `yyyy-MM-dd`. **Has limits.** |
| [`AddCalendarDateComparison`](docs/reconciliationutils/Documentation/Definition.md#addcalendardatecomparisonsimple-addcalendardatecomparison) | name, leftPointer, rightPointer, leftFormat, rightFormat, toleranceDays, nullPolicy | – | The same, with a tolerance in calendar days. **Has limits.** |
| [`AddInstantComparisonSimple`](docs/reconciliationutils/Documentation/Definition.md#addinstantcomparisonsimple-addinstantcomparison) | name, leftPointer, rightPointer | – | Compares a moment in time, as text with an offset or `Z`, such as `2026-09-26T14:30:00Z`. A value without an offset is invalid. **Has limits.** |
| [`AddInstantComparison`](docs/reconciliationutils/Documentation/Definition.md#addinstantcomparisonsimple-addinstantcomparison) | name, leftPointer, rightPointer, toleranceSeconds, nullPolicy | – | The same, with a tolerance in seconds. **Has limits.** |
| [`LoadDefinitionJson`](docs/reconciliationutils/Documentation/Definition.md#loaddefinitionjson) | definitionJson | – | Replaces the whole definition with one from JSON. With any problem, the definition from before stays. **Has limits.** |
| [`GetDefinitionJson`](docs/reconciliationutils/Documentation/Definition.md#getdefinitionjson) | – | definitionJson | Gives the current definition as JSON, to save and load again. **Has limits.** |
| [`ValidateDefinitionJson`](docs/reconciliationutils/Documentation/Definition.md#validatedefinitionjson) | definitionJson | errorCount, reportJson | Checks a definition without loading it. **`true` means only that the check ran:** the definition is valid when `errorCount` is 0 too. **Has limits.** |
| [`ConfigureLimits`](docs/reconciliationutils/Documentation/Definition.md#configurelimits) | maximumRowsPerSide, maximumInputCharactersPerSide, maximumResults, maximumDifferenceDetails | – | Sets how large the input and the results of a run may be. A run over a limit fails whole. **Has limits.** |
| [`ConfigureOutputLimit`](docs/reconciliationutils/Documentation/Definition.md#configureoutputlimit) | maximumOutputCharacters | – | Sets how long the text from `ExportResultsJson` and `GetResultJson` may be: 16,000,000 when not set, 64,000,000 at most. **It keeps the results**, so you can ask for a refused text again. **Has limits.** |
| [`ConfigureTableLimits`](docs/reconciliationutils/Documentation/Definition.md#configuretablelimits) | maximumColumns, maximumCells, maximumValueCharacters | – | Sets how large a DataTable may be: 100 columns, 2,000,000 cells and 4,096 characters in one value when not set. **Has limits.** |

### ReconciliationUtils: Run

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ReconcileJson`](docs/reconciliationutils/Documentation/Run.md#reconcilejson) | leftJson, rightJson | exceptionCount | Compares two JSON arrays of objects. `true` means that the run is complete, also when records do not match. **`exceptionCount` is -1 when the run failed. 0 does not prove that anything was compared:** it is also 0 for two empty inputs, and without comparisons only the keys are matched. **Has limits.** |
| [`ReconcileDataTables`](docs/reconciliationutils/Documentation/Run.md#reconciledatatables) | leftTable, rightTable | exceptionCount | Compares two DataTables, for example from Excel, CSV or a database, and never changes them. `true` means that the run is complete, also when records do not match. **`exceptionCount` is -1 when the run failed. 0 does not prove that anything was compared:** it is also 0 for two empty tables, and without comparisons only the keys are matched. **Has limits.** |

### ReconciliationUtils: Results

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetSummary`](docs/reconciliationutils/Documentation/Results.md#getsummary) | – | leftRowCount, rightRowCount, matchedPairCount, exceptionCount | Gives the main counts of the last run. `exceptionCount` is -1 when there are no results to count. **Has limits.** |
| [`GetSummaryJson`](docs/reconciliationutils/Documentation/Results.md#getsummaryjson) | – | summaryJson | Gives all counts of the last run as JSON, and if both inputs were empty. **Has limits.** |
| [`ResetResultCursor`](docs/reconciliationutils/Documentation/Results.md#resetresultcursor) | – | – | Starts again at the first exception. **Has limits.** |
| [`TryReadNextException`](docs/reconciliationutils/Documentation/Results.md#tryreadnextexception) | – | hasItem, resultId, kind, keyJson, leftRowIndex, rightRowIndex, reason, differenceCount | Gives the next result that is not a match. `hasItem` is `false` when there are no more. `kind` is a fixed code such as `Different` or `OnlyLeft`. A row index is -1 when that side has no row, or several. **Has limits.** |
| [`TryReadNextDifference`](docs/reconciliationutils/Documentation/Results.md#tryreadnextdifference) | – | hasItem, ruleName, reasonCode, leftValueJson, rightValueJson, explanation | Gives the next field that differs or cannot be compared, of the exception that you read last. `hasItem` is `false` when there are no more. A missing value is null, and a null in the input is the text `null`. **Has limits.** |
| [`GetResultJson`](docs/reconciliationutils/Documentation/Results.md#getresultjson) | resultId | resultJson | Gives everything about one result, with all rows of a duplicate key. A text over the output limit is refused, and the results stay. **Has limits.** |
| [`ExportResultsJson`](docs/reconciliationutils/Documentation/Results.md#exportresultsjson) | runLabel | reportJson | Gives one JSON report of the last run: your label, the definition, the counts and every result. **The report has your data.** A report over the output limit is refused, and the results stay. **Has limits.** |
| [`ClearResults`](docs/reconciliationutils/Documentation/Results.md#clearresults) | – | – | Removes the results of the last run. It also returns `true` when there are none. |

## ResourceLockUtils

Locks on named resources (a legacy login, a license seat, a shared workbook) that any thread can release and that every robot on a machine shares, including Server Bots under other Windows accounts: token-owned leases that end on their own if a holder crashes or hangs, single locks or pools with a capacity.

**Namespace:** `ResourceLockAutomation` | **Assembly:** `ResourceLockAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/resourcelockutils/README.md) · [Examples and limits](docs/resourcelockutils/Documentation/README.md)

**A lock that is taken is a normal result:** the method returns `true`, and `acquired` is `false`.

**The rights of the lock folder protect the locks of the `Machine` scope.** An account that can create files in it can free or block a lock, and in the default folder every user of the machine can. More in [Notes & Caveats](docs/resourcelockutils/README.md#notes--caveats).

`scope` is `Process` (this Robot Runtime) or `Machine` (every robot on the machine). `resource` is the name of what you lock, and `holder` is who holds it, typically the robot name.

**Jump to:** [Acquire](#resourcelockutils-acquire) · [Hold](#resourcelockutils-hold) · [Inspect](#resourcelockutils-inspect) · [Setup and operations](#resourcelockutils-setup-and-operations)

### ResourceLockUtils: Acquire

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryAcquireLock`](docs/resourcelockutils/Documentation/Acquire.md#tryacquirelock) | scope, resource, holder, leaseSeconds | acquired, token, currentHolder | Takes a lock now if it is free, without waiting. Keep the `token`: `RenewLock` and `ReleaseLock` need it. The lock ends after `leaseSeconds` unless you renew it. **Has limits.** |
| [`AcquireLock`](docs/resourcelockutils/Documentation/Acquire.md#acquirelock) | scope, resource, holder, leaseSeconds, waitMilliseconds | acquired, token, currentHolder | Waits for a lock, and takes it as soon as it is free. `acquired` is `false` when the wait ended first. Run it on an asynchronous link, because it blocks while it waits. **Has limits.** |
| [`TryAcquireSlot`](docs/resourcelockutils/Documentation/Acquire.md#tryacquireslot) | scope, resource, capacity, holder, leaseSeconds | acquired, token, holderCount | Takes one of `capacity` slots now if one is free, for a pool of licenses, logins or sessions. Every caller must give the same `capacity`. **Has limits.** |
| [`AcquireSlot`](docs/resourcelockutils/Documentation/Acquire.md#acquireslot) | scope, resource, capacity, holder, leaseSeconds, waitMilliseconds | acquired, token, holderCount | Waits for one of `capacity` slots, and takes it as soon as one is free. Every caller must give the same `capacity`. Run it on an asynchronous link, because it blocks while it waits. **Has limits.** |

### ResourceLockUtils: Hold

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`RenewLock`](docs/resourcelockutils/Documentation/Hold.md#renewlock) | scope, resource, token, leaseSeconds | renewed, expiresInSeconds | Extends a lock or slot to `leaseSeconds` from now, from any thread. **`false` does not mean that the lock is lost:** try again before it ends. Only `true` with `renewed` = `false` means that it is lost: then stop using the resource. **Has limits.** |
| [`ReleaseLock`](docs/resourcelockutils/Documentation/Hold.md#releaselock) | scope, resource, token | released | Releases a lock or slot, from any thread. **`false` does not mean that the lock is lost:** it may still be held, so try again. Only `true` with `released` = `false` means that it was lost before: your work may have overlapped with another holder's. **Has limits.** |

### ResourceLockUtils: Inspect

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetLockStatus`](docs/resourcelockutils/Documentation/Inspect.md#getlockstatus) | scope, resource | held, holders, expiresInSeconds, holderCount | Tells if a resource is held, by whom, and in how many seconds the first lease ends. Changes nothing. **Has limits.** |
| [`GetLocksJson`](docs/resourcelockutils/Documentation/Inspect.md#getlocksjson) | scope | locksJson | Gives every held lock and slot in the scope as JSON, with the holder and the lease end. Changes nothing. **Has limits.** |

### ResourceLockUtils: Setup and operations

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ForceReleaseLock`](docs/resourcelockutils/Documentation/SetupAndOperations.md#forcereleaselock) | scope, resource, confirmForceRelease | releasedCount | Releases a resource whatever holds it, for an operator who knows that the holder is gone. `confirmForceRelease` must be `true`. It does not stop the holder. **Has limits.** |
| [`ConfigureLockFolder`](docs/resourcelockutils/Documentation/SetupAndOperations.md#configurelockfolder) | folderPath | – | Sets the folder for the locks of the `Machine` scope: an absolute local path, or empty for the default. Every robot that shares locks must use the same folder. **Has limits.** |
| [`ValidateLockFolder`](docs/resourcelockutils/Documentation/SetupAndOperations.md#validatelockfolder) | – | usable, reportJson | Checks if this robot can use the lock folder, and reports what is not safe. Run it once under each robot account when you set up a server. **Read the warnings also when `usable` is `true`.** **Has limits.** |

## ScreenCaptureUtils

Takes pictures of the screen, a region or a window, for a file or the clipboard. Also compares the screen with a saved picture, and marks or covers parts of a saved picture.

**Namespace:** `ScreenCaptureAutomation` | **Assembly:** `ScreenCaptureAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/screencaptureutils/README.md) · [Examples and limits](docs/screencaptureutils/Documentation/README.md)

**Coordinates are not the same everywhere.** Core Capture and Verification & Comparison use pixels of the screen, over all monitors. Annotation & Redaction uses pixels of the saved picture: (0, 0) is its top-left corner. [How to convert them](docs/screencaptureutils/Documentation/AnnotationAndRedaction.md#converting-screen-coordinates-to-image-coordinates).

`hWnd` is the handle of a window, for example from `WindowUtils.FindWindowByTitle`.

**Jump to:** [Properties](#screencaptureutils-properties) · [Core Capture](#screencaptureutils-core-capture) · [Verification & Comparison](#screencaptureutils-verification--comparison) · [Annotation & Redaction](#screencaptureutils-annotation--redaction)

### ScreenCaptureUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`ExcludeCapturesFromClipboardHistory`](docs/screencaptureutils/Documentation/Properties.md#excludecapturesfromclipboardhistory) | true/false | can be set | Keeps the pictures of the `...ToClipboard` methods out of the clipboard history (Win+V) and the cloud clipboard. `true` when not set. **Has limits.** |

### ScreenCaptureUtils: Core Capture

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`CaptureAllScreens`](docs/screencaptureutils/Documentation/CoreCapture.md#captureallscreens-captureallscreenstofile-captureallscreenstoclipboard) | – | image | Captures all monitors as one picture, a `Bitmap` in memory. **You must dispose it.** **Has limits.** |
| [`CaptureAllScreensToFile`](docs/screencaptureutils/Documentation/CoreCapture.md#captureallscreens-captureallscreenstofile-captureallscreenstoclipboard) | filePath | – | Captures all monitors as one picture and saves it to a file. An existing file is replaced. **Has limits.** |
| [`CaptureAllScreensToClipboard`](docs/screencaptureutils/Documentation/CoreCapture.md#captureallscreens-captureallscreenstofile-captureallscreenstoclipboard) | – | – | Captures all monitors as one picture and copies it to the clipboard. **Has limits.** |
| [`CaptureScreen`](docs/screencaptureutils/Documentation/CoreCapture.md#capturescreen-capturescreentofile-capturescreentoclipboard) | screenIndex | image | Captures one monitor as a `Bitmap` in memory. **You must dispose it.** **Has limits.** |
| [`CaptureScreenToFile`](docs/screencaptureutils/Documentation/CoreCapture.md#capturescreen-capturescreentofile-capturescreentoclipboard) | screenIndex, filePath | – | Captures one monitor and saves the picture to a file. An existing file is replaced. **Has limits.** |
| [`CaptureScreenToClipboard`](docs/screencaptureutils/Documentation/CoreCapture.md#capturescreen-capturescreentofile-capturescreentoclipboard) | screenIndex | – | Captures one monitor and copies the picture to the clipboard. **Has limits.** |
| [`GetScreenCount`](docs/screencaptureutils/Documentation/CoreCapture.md#getscreencount) | – | count | Tells how many monitors this session has, to check a `screenIndex` before you use it. **Has limits.** |
| [`CaptureRegion`](docs/screencaptureutils/Documentation/CoreCapture.md#captureregion-captureregiontofile-captureregiontoclipboard) | left, top, width, height | image | Captures a part of the screen as a `Bitmap` in memory. **You must dispose it.** **Has limits.** |
| [`CaptureRegionToFile`](docs/screencaptureutils/Documentation/CoreCapture.md#captureregion-captureregiontofile-captureregiontoclipboard) | left, top, width, height, filePath | – | Captures a part of the screen and saves the picture to a file. An existing file is replaced. **Has limits.** |
| [`CaptureRegionToClipboard`](docs/screencaptureutils/Documentation/CoreCapture.md#captureregion-captureregiontofile-captureregiontoclipboard) | left, top, width, height | – | Captures a part of the screen and copies the picture to the clipboard. **Has limits.** |
| [`CaptureWindow`](docs/screencaptureutils/Documentation/CoreCapture.md#capturewindow-capturewindowtofile-capturewindowtoclipboard) | hWnd | image | Captures one window, also when other windows cover it, as a `Bitmap` in memory. **You must dispose it.** **Has limits.** |
| [`CaptureWindowToFile`](docs/screencaptureutils/Documentation/CoreCapture.md#capturewindow-capturewindowtofile-capturewindowtoclipboard) | hWnd, filePath | – | Captures one window, also when other windows cover it, and saves the picture to a file. An existing file is replaced. **Has limits.** |
| [`CaptureWindowToClipboard`](docs/screencaptureutils/Documentation/CoreCapture.md#capturewindow-capturewindowtofile-capturewindowtoclipboard) | hWnd | – | Captures one window, also when other windows cover it, and copies the picture to the clipboard. **Has limits.** |
| [`CaptureActiveWindow`](docs/screencaptureutils/Documentation/CoreCapture.md#captureactivewindow-captureactivewindowtofile-captureactivewindowtoclipboard) | – | image | Captures the window that is active now as a `Bitmap` in memory. **You must dispose it.** **Has limits.** |
| [`CaptureActiveWindowToFile`](docs/screencaptureutils/Documentation/CoreCapture.md#captureactivewindow-captureactivewindowtofile-captureactivewindowtoclipboard) | filePath | – | Captures the window that is active now and saves the picture to a file. An existing file is replaced. **Has limits.** |
| [`CaptureActiveWindowToClipboard`](docs/screencaptureutils/Documentation/CoreCapture.md#captureactivewindow-captureactivewindowtofile-captureactivewindowtoclipboard) | – | – | Captures the window that is active now and copies the picture to the clipboard. **Has limits.** |
| [`CaptureAroundPoint`](docs/screencaptureutils/Documentation/CoreCapture.md#capturearoundpoint-capturearoundpointtofile-capturearoundpointtoclipboard) | x, y, width, height | image | Captures a part of the screen with a point in its center as a `Bitmap` in memory. **You must dispose it.** **Has limits.** |
| [`CaptureAroundPointToFile`](docs/screencaptureutils/Documentation/CoreCapture.md#capturearoundpoint-capturearoundpointtofile-capturearoundpointtoclipboard) | x, y, width, height, filePath | – | Captures a part of the screen with a point in its center and saves the picture to a file. An existing file is replaced. **Has limits.** |
| [`CaptureAroundPointToClipboard`](docs/screencaptureutils/Documentation/CoreCapture.md#capturearoundpoint-capturearoundpointtofile-capturearoundpointtoclipboard) | x, y, width, height | – | Captures a part of the screen with a point in its center and copies the picture to the clipboard. **Has limits.** |
| [`CaptureStepEvidence`](docs/screencaptureutils/Documentation/CoreCapture.md#capturestepevidence) | stepName, folderPath | fullPath | Captures all monitors to a PNG file with a number, the step name and the time in its name, such as `001_LoggedIn_20260917_090512.png`. **Has limits.** |

### ScreenCaptureUtils: Verification & Comparison

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetRegionHash`](docs/screencaptureutils/Documentation/VerificationAndComparison.md#getregionhash) | left, top, width, height | hash | Makes a short code for how a region looks, for a cheap "did this change?". The same code does not prove that nothing changed. **Has limits.** |
| [`WaitForRegionToChangeSimple`](docs/screencaptureutils/Documentation/VerificationAndComparison.md#waitforregiontochangesimple) | left, top, width, height, timeoutMs, pollIntervalMs | `false` = no change in time. If `message` has text, it is an error | Waits until a region looks different, or the time is over. **Has limits.** |
| [`WaitForRegionToChange`](docs/screencaptureutils/Documentation/VerificationAndComparison.md#waitforregiontochange) | left, top, width, height, timeoutMs, pollIntervalMs | timedOut | The same wait. `timedOut` tells "no change in time" from an error. **Has limits.** |
| [`CompareRegionToBaselineSimple`](docs/screencaptureutils/Documentation/VerificationAndComparison.md#compareregiontobaselinesimple) | left, top, width, height, baselineImagePath, tolerancePercent | actualDifferencePercent | Compares a region with a saved picture. `false` = too different. If `message` has text, it is an error. **Has limits.** |
| [`CompareRegionToBaseline`](docs/screencaptureutils/Documentation/VerificationAndComparison.md#compareregiontobaseline) | left, top, width, height, baselineImagePath, tolerancePercent | actualDifferencePercent, comparisonCompleted | The same comparison. `comparisonCompleted` tells "too different" from an error. **Has limits.** |

### ScreenCaptureUtils: Annotation & Redaction

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`DrawHighlightBox`](docs/screencaptureutils/Documentation/AnnotationAndRedaction.md#drawhighlightbox) | imagePath, left, top, right, bottom, colorRef [lineWidth = 3]<br>**or** imagePath, left, top, right, bottom, red, green, blue [lineWidth = 3]<br>**or** imagePath, left, top, right, bottom, color [lineWidth = 3] | – | Draws the lines of a box on a saved picture. **Changes the file itself.** **Has limits.** |
| [`DrawArrowToPoint`](docs/screencaptureutils/Documentation/AnnotationAndRedaction.md#drawarrowtopoint) | imagePath, x, y, colorRef [length = 40] [lineWidth = 3]<br>**or** imagePath, x, y, red, green, blue [length = 40] [lineWidth = 3]<br>**or** imagePath, x, y, color [length = 40] [lineWidth = 3] | – | Draws an arrow on a saved picture that points at the given place. **Changes the file itself.** **Has limits.** |
| [`RedactRegion`](docs/screencaptureutils/Documentation/AnnotationAndRedaction.md#redactregion) | imagePath, left, top, width, height [colorRef = 0x000000]<br>**or** imagePath, left, top, width, height, red, green, blue<br>**or** imagePath, left, top, width, height, color | – | Covers a part of a saved picture with a solid color, black unless you choose another. **Changes the file itself. After `false`, do not send or keep the file:** usually it is not redacted. **Has limits.** |

## ServiceUtils

Queries, starts, stops, restarts, pauses, resumes and configures the startup type of Windows services.

**Namespace:** `ServiceAutomation` | **Assembly:** `ServiceAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/serviceutils/README.md) · [Examples and limits](docs/serviceutils/Documentation/README.md)

**Every `serviceName` is the service name (`Spooler`), not the display name (`Print Spooler`).** A display name gives "not installed"; use `TryFindFirstServiceNameByDisplayName` first. **`SetStartType` can harm the computer** if you disable a service Windows or protection software needs. More in [Notes & Caveats](docs/serviceutils/README.md#notes--caveats).

**Jump to:** [Query](#serviceutils-query) · [Control](#serviceutils-control) · [Configuration](#serviceutils-configuration)

### ServiceUtils: Query

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsServiceInstalledSimple`](docs/serviceutils/Documentation/Query.md#isserviceinstalledsimple) | serviceName | – | Tells if a service is installed. **`false` has a `message` both for "not installed" and for a failure.** Use `IsServiceInstalled` to tell them apart. **Has limits.** |
| [`IsServiceInstalled`](docs/serviceutils/Documentation/Query.md#isserviceinstalled) | serviceName | querySucceeded | Tells if a service is installed. **`false` with `querySucceeded` `true` and no `message` means: not installed.** With `querySucceeded` `false`, the query failed. **Has limits.** |
| [`IsRunningSimple`](docs/serviceutils/Documentation/Query.md#isrunningsimple) | serviceName | – | Tells if a service is installed and running. **`false` without a `message` means: installed, but not running. A service that is not installed gives a `message`.** **Has limits.** |
| [`IsRunning`](docs/serviceutils/Documentation/Query.md#isrunning) | serviceName | querySucceeded | Tells if a service is installed and running. **`false` without a `message` means: installed, but not running. A service that is not installed gives a `message`, and `querySucceeded` `false`.** **Has limits.** |
| [`TryGetStatusAsServiceControllerStatus`](docs/serviceutils/Documentation/Query.md#trygetstatusasservicecontrollerstatus) | serviceName | status | Gets a service's current status as `ServiceControllerStatus` (needs the `System.ServiceProcess` assembly). **Has limits.** |
| [`TryGetStatus`](docs/serviceutils/Documentation/Query.md#trygetstatus) | serviceName | status | Gets a service's current status as the repository-owned `ServiceStatus` enum, so no `System.ServiceProcess` reference is needed. **Has limits.** |
| [`TryGetStartType`](docs/serviceutils/Documentation/Query.md#trygetstarttype) | serviceName | startType | Gets a service's configured startup type, including `AutomaticDelayedStart`. **Has limits.** |
| [`ListServiceNames`](docs/serviceutils/Documentation/Query.md#listservicenames) | – | returns the names as a list, **no message** | Gets the service names of all installed services. **Empty also when the query failed, and without drivers. Do not check for protection software with it.** **Has limits.** |
| [`ListServiceNamesDelimited`](docs/serviceutils/Documentation/Query.md#listservicenamesdelimited) | [delimiter = ","] | returns the names as one text, **no message** | Gets the service names joined by `delimiter`, for designers without a `List<string>` proxy. **Empty also when the query failed, and without drivers. Do not check for protection software with it.** **Has limits.** |
| [`FindServiceNamesByDisplayName`](docs/serviceutils/Documentation/Query.md#findservicenamesbydisplayname) | displayName [exactMatch = true] | returns the names as a list, **no message** | Finds installed services whose display name matches `displayName` (case-insensitive). **Empty also when the query failed, and without drivers. Do not check for protection software with it.** **Has limits.** |
| [`TryFindFirstServiceNameByDisplayName`](docs/serviceutils/Documentation/Query.md#tryfindfirstservicenamebydisplayname) | displayName [exactMatch = true] | serviceName | Finds the service name when exactly one service matches `displayName` (case-insensitive). Returns `false` on no match, query failure, or several matches (`message` names them). **Has limits.** |
| [`FindServiceNamesByDisplayNameDelimited`](docs/serviceutils/Documentation/Query.md#findservicenamesbydisplaynamedelimited) | displayName [exactMatch = true] [delimiter = ","] | returns the names as one text, **no message** | Same as `FindServiceNamesByDisplayName`, joined by `delimiter`. **Empty also when the query failed, and without drivers. Do not check for protection software with it.** **Has limits.** |
| [`TryListServiceNamesDelimited`](docs/serviceutils/Documentation/Query.md#trylistservicenamesdelimited) | [includeDrivers = false] [delimiter = ","] | serviceNames | Gets the service names as delimited text, optionally with drivers, and returns `false` on failure or if a name contains `delimiter`. **`true` with an empty text means: nothing found.** **Has limits.** |
| [`TryFindServiceNamesByDisplayNameDelimited`](docs/serviceutils/Documentation/Query.md#tryfindservicenamesbydisplaynamedelimited) | displayName [exactMatch = true] [includeDrivers = false] [delimiter = ","] | serviceNames | Finds services matching `displayName` as delimited text, optionally with drivers, and returns `false` on empty input, failure, or if a name contains `delimiter`. **`true` with an empty text means: nothing found.** **Has limits.** |

### ServiceUtils: Control

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`StartServiceSimple`](docs/serviceutils/Documentation/Control.md#startservicesimple) | serviceName, timeoutMs | – | Starts a service and waits for `Running`. **`true` with text in `message`: it was already running.** **Has limits.** |
| [`StartService`](docs/serviceutils/Documentation/Control.md#startservice) | serviceName, timeoutMs | wasAlreadyRunning | Starts a service and waits for `Running`, reporting an already-running service via `wasAlreadyRunning` so `message` stays `null` on success. **Has limits.** |
| [`StopServiceSimple`](docs/serviceutils/Documentation/Control.md#stopservicesimple) | serviceName, timeoutMs | – | Stops active dependent services first, then the service, and waits for `Stopped`. **`true` with text in `message`: it was already stopped, or dependent services were stopped.** **Has limits.** |
| [`StopService`](docs/serviceutils/Documentation/Control.md#stopservice) | serviceName, timeoutMs | wasAlreadyStopped | Stops active dependent services first, then the service, reporting an already-stopped service via `wasAlreadyStopped`. **`true` with text in `message`: the names of the dependent services that were stopped.** **Has limits.** |
| [`RestartServiceSimple`](docs/serviceutils/Documentation/Control.md#restartservicesimple) | serviceName, timeoutMs | – | Stops then starts a service and its active dependent services, skipping the start if the stop fails. **`true` with text in `message`: the names of the dependent services. `false` also when the service itself was restarted, but a dependent service does not run.** **Has limits.** |
| [`RestartService`](docs/serviceutils/Documentation/Control.md#restartservice) | serviceName, timeoutMs | wasAlreadyStopped | Same as `RestartServiceSimple`, plus `wasAlreadyStopped` from the stop phase. **`true` with text in `message`: the names of the dependent services. `false` also when the service itself was restarted, but a dependent service does not run.** **Has limits.** |
| [`PauseServiceSimple`](docs/serviceutils/Documentation/Control.md#pauseservicesimple) | serviceName | – | Pauses a running service. **`true` means that Windows accepted the request; it does not wait. `true` with text in `message`: it was already paused.** **Has limits.** |
| [`PauseService`](docs/serviceutils/Documentation/Control.md#pauseservice) | serviceName | wasAlreadyPaused | Pauses a running service, reporting an already-paused service via `wasAlreadyPaused`. **`true` means that Windows accepted the request; it does not wait.** **Has limits.** |
| [`ResumeServiceSimple`](docs/serviceutils/Documentation/Control.md#resumeservicesimple) | serviceName | – | Resumes a paused service. **`true` means that Windows accepted the request; it does not wait. `true` with text in `message`: it was already running.** **Has limits.** |
| [`ResumeService`](docs/serviceutils/Documentation/Control.md#resumeservice) | serviceName | wasAlreadyRunning | Resumes a paused service, reporting an already-running service via `wasAlreadyRunning`. **`true` means that Windows accepted the request; it does not wait.** **Has limits.** |
| [`WaitForServiceStatus`](docs/serviceutils/Documentation/Control.md#waitforservicestatus) | serviceName, expectedStatus, timeoutMs | – | Waits for a service to reach `expectedStatus`, or until `timeoutMs` elapses. Both `ServiceStatus` and `ServiceControllerStatus` work. **Has limits.** |

### ServiceUtils: Configuration

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetStartType`](docs/serviceutils/Documentation/Configuration.md#setstarttype) | serviceName, startType | – | Sets a service's startup type, including `AutomaticDelayedStart`. Refuses drivers, `Boot`, and `System`. **Can harm the computer** if you disable a service Windows or protection software needs. **Has limits.** |

## SessionUtils

Reports on and acts on Windows session/workstation state on the local machine: session identity and kind, session enumeration and connect state, logged-on user, lock and input desktop, idle time, uptime, and lock/disconnect actions.

**Namespace:** `SessionAutomation` | **Assembly:** `SessionAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/sessionutils/README.md) · [Examples and limits](docs/sessionutils/Documentation/README.md)

`sessionId` is the ID of a session on this machine, such as from [EnumerateSessionsJson](docs/sessionutils/Documentation/State.md#enumeratesessionsjson). `timeoutMs` and `pollIntervalMs` are milliseconds.

**A `false` from the check methods can also mean that the check failed, and not that the answer is "no".** Which one it is says each row, and [Notes & Caveats](docs/sessionutils/README.md#notes--caveats).

**Jump to:** [Identity](#sessionutils-identity) · [State](#sessionutils-state) · [Desktop](#sessionutils-desktop) · [IdleTime](#sessionutils-idletime) · [Uptime](#sessionutils-uptime) · [Wait](#sessionutils-wait) · [Actions](#sessionutils-actions)

### SessionUtils: Identity

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetCurrentSessionId`](docs/sessionutils/Documentation/Identity.md#getcurrentsessionid-getactiveconsolesessionid) | – | sessionId | Gets the ID of the session that this process actually runs in. It is not the ID of the console session over a Remote Desktop connection. **Has limits.** |
| [`GetActiveConsoleSessionId`](docs/sessionutils/Documentation/Identity.md#getcurrentsessionid-getactiveconsolesessionid) | – | sessionId | Gets the ID of the session that is attached to the machine's physical console. **Has limits.** |
| [`IsCurrentSessionOnConsole`](docs/sessionutils/Documentation/Identity.md#iscurrentsessiononconsole) | – | – | Tells if this process runs in the session that is attached to the physical console. **`false` has a `message` both for "not on the console" and for a failed check.** **Has limits.** |
| [`GetCurrentSessionKind`](docs/sessionutils/Documentation/Identity.md#getcurrentsessionkind) | – | kind | Gets the kind of this session: `Console`, `Rdp`, `Service`, `Other` or `Unknown`. **`true` with `Unknown` means a disconnected session: find them by connect state alone.** **Has limits.** |
| [`IsRunningAsServiceSession`](docs/sessionutils/Documentation/Identity.md#isrunningasservicesession) | – | – | Tells if this process runs in Session 0, the isolated session of the Windows services. **`false` has a `message` both for "not Session 0" and for a failed check.** **Has limits.** |

### SessionUtils: State

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetSessionKind`](docs/sessionutils/Documentation/State.md#getsessionkind) | sessionId | kind | Gets the kind of a session by its ID. Returns `false` for a session that does not exist. **`true` with `Unknown` means a disconnected session: find them by connect state alone.** **Has limits.** |
| [`GetCurrentSessionConnectState`](docs/sessionutils/Documentation/State.md#getcurrentsessionconnectstate-getsessionconnectstate) | – | state | Gets the connect state of this session, such as `Active` or `Disconnected`. **Has limits.** |
| [`GetSessionConnectState`](docs/sessionutils/Documentation/State.md#getcurrentsessionconnectstate-getsessionconnectstate) | sessionId | state | Gets the connect state of a session by its ID. **Has limits.** |
| [`IsCurrentSessionDisconnected`](docs/sessionutils/Documentation/State.md#iscurrentsessiondisconnected-issessiondisconnected) | – | – | Tells if this session is disconnected, the state that a Remote Desktop disconnect leaves. **`false` has a `message` both for "not disconnected" and for a failed check.** **Has limits.** |
| [`IsSessionDisconnected`](docs/sessionutils/Documentation/State.md#iscurrentsessiondisconnected-issessiondisconnected) | sessionId | – | Tells if a session by its ID is disconnected. **`false` has a `message` both for "not disconnected" and for a failed check.** **Has limits.** |
| [`GetCurrentSessionUser`](docs/sessionutils/Documentation/State.md#getcurrentsessionuser-getsessionuser) | – | userName, domainName | Gets the logged-on user and domain of this session. An empty text means that nobody is logged on, for example in Session 0. **Has limits.** |
| [`GetSessionUser`](docs/sessionutils/Documentation/State.md#getcurrentsessionuser-getsessionuser) | sessionId | userName, domainName | Gets the logged-on user and domain of a session by its ID. **Has limits.** |
| [`EnumerateSessionsJson`](docs/sessionutils/Documentation/State.md#enumeratesessionsjson) | connectStateFilter | json | Enumerates every session of the machine as a JSON array, with the state, user, domain and kind of each. The filter takes connect state names or defined numbers, such as "Active,Disconnected"; an empty text or `null` gives every session. **Has limits.** |

### SessionUtils: Desktop

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsWorkstationLockedSimple`](docs/sessionutils/Documentation/DesktopAndLock.md#isworkstationlocked-isworkstationlockedsimple) | – | – | Tells if the workstation is locked, by the authoritative session-flags check. **`false` does not prove that the screen is unlocked.** **Has limits.** |
| [`IsWorkstationLocked`](docs/sessionutils/Documentation/DesktopAndLock.md#isworkstationlocked-isworkstationlockedsimple) | – | querySucceeded | The same check, and it also says whether Windows could answer it. **Unlocked is only `false` with `querySucceeded` `true`.** **Has limits.** |
| [`IsSessionInteractiveSimple`](docs/sessionutils/Documentation/DesktopAndLock.md#issessioninteractive-issessioninteractivesimple) | – | – | Tells if this session has a visible window station - `false` in Session 0. **`false` has a `message` both for "not interactive" and for a failed check.** **Has limits.** |
| [`IsSessionInteractive`](docs/sessionutils/Documentation/DesktopAndLock.md#issessioninteractive-issessioninteractivesimple) | – | querySucceeded | The same check, and it also says whether Windows could answer it. **`false` with `querySucceeded` `true` is a real "no".** **Has limits.** |
| [`IsInputDesktopAvailableSimple`](docs/sessionutils/Documentation/DesktopAndLock.md#isinputdesktopavailable-isinputdesktopavailablesimple) | – | – | Tells if the `Default` input desktop is open and the workstation is unlocked. **`false` has a `message` both for "not available" and for a failed check.** **Has limits.** |
| [`IsInputDesktopAvailable`](docs/sessionutils/Documentation/DesktopAndLock.md#isinputdesktopavailable-isinputdesktopavailablesimple) | – | querySucceeded | The same check, and it also says whether Windows could answer it. **`false` with `querySucceeded` `true` is a real "no".** **Has limits.** |

### SessionUtils: IdleTime

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetIdleTimeMilliseconds`](docs/sessionutils/Documentation/IdleTime.md#getidletimemilliseconds) | – | idleMilliseconds | Gets how long since the last keyboard or mouse input in this session, in milliseconds. **Has limits.** |

### SessionUtils: Uptime

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetCurrentSessionUptime`](docs/sessionutils/Documentation/Uptime.md#getcurrentsessionuptime) | – | milliseconds | Gets how long this session has been logged on, in milliseconds. **Has limits.** |
| [`GetSystemUptime`](docs/sessionutils/Documentation/Uptime.md#getsystemuptime) | – | milliseconds | Gets how long the machine has been running since it last booted, in milliseconds. A different clock from the session uptime. **Has limits.** |

### SessionUtils: Wait

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForSessionConnectState`](docs/sessionutils/Documentation/Wait.md#waitforsessionconnectstate-waitforsessionconnectstatesimple) | sessionId, expectedState, timeoutMs, pollIntervalMs | timedOut | Polls until a session has the wanted connect state. **`false` is also the result when the time is over; `timedOut` says which.** **Has limits.** |
| [`WaitForSessionConnectStateSimple`](docs/sessionutils/Documentation/Wait.md#waitforsessionconnectstate-waitforsessionconnectstatesimple) | sessionId, expectedState, timeoutMs, pollIntervalMs | – | The same wait, without `timedOut`. **`false` is also the result when the time is over; `message` has text in both cases.** **Has limits.** |
| [`WaitForInputDesktopAvailable`](docs/sessionutils/Documentation/Wait.md#waitforinputdesktopavailable-waitforinputdesktopavailablesimple) | timeoutMs, pollIntervalMs | timedOut | Waits until the `Default` input desktop is available and the workstation is unlocked, for example after a UAC prompt. **`false` is also the result when the time is over; `timedOut` says which.** **Has limits.** |
| [`WaitForInputDesktopAvailableSimple`](docs/sessionutils/Documentation/Wait.md#waitforinputdesktopavailable-waitforinputdesktopavailablesimple) | timeoutMs, pollIntervalMs | – | The same wait, without `timedOut`. **`false` is also the result when the time is over; `message` has text in both cases.** **Has limits.** |
| [`WaitForWorkstationUnlocked`](docs/sessionutils/Documentation/Wait.md#waitforworkstationunlocked-waitforworkstationunlockedsimple) | timeoutMs, pollIntervalMs | timedOut | Waits until the workstation is unlocked by somebody else; it never performs an unlock itself. **`false` is also the result when the time is over; `timedOut` says which.** **Has limits.** |
| [`WaitForWorkstationUnlockedSimple`](docs/sessionutils/Documentation/Wait.md#waitforworkstationunlocked-waitforworkstationunlockedsimple) | timeoutMs, pollIntervalMs | – | The same wait, without `timedOut`. **`false` is also the result when the time is over; `message` has text in both cases.** **Has limits.** |

### SessionUtils: Actions

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`LockWorkstation`](docs/sessionutils/Documentation/Actions.md#lockworkstation) | – | – | Locks the workstation from this session's interactive desktop, and so ends its desktop interaction. **`true` means that Windows accepted the request, not that the screen is locked yet.** **Has limits.** |
| [`DisconnectSession`](docs/sessionutils/Documentation/Actions.md#disconnectsession-disconnectcurrentsession) | sessionId | – | Disconnects a session by its ID (not logoff), never Session 0. **`true` means that Windows accepted the request, not that it happened.** **Has limits.** |
| [`DisconnectCurrentSession`](docs/sessionutils/Documentation/Actions.md#disconnectsession-disconnectcurrentsession) | – | – | Disconnects this session (not logoff). Fails in Session 0. **`true` means that Windows accepted the request, not that it happened.** **Has limits.** |

## StackUtils

Provides an instance-local, in-memory LIFO stack for variable-count RPA work.

**Namespace:** `StackAutomation` | **Assembly:** `StackAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/stackutils/README.md) · [Examples and limits](docs/stackutils/Documentation/README.md)

**Jump to:** [Properties](#stackutils-properties) · [Configuration](#stackutils-configuration) · [Push](#stackutils-push) · [Read](#stackutils-read) · [Remove](#stackutils-remove) · [Query](#stackutils-query)

### StackUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`MaximumItems`](docs/stackutils/Documentation/Configuration.md#maximumitems-setmaximumitems-getmaximumitems) | number | can be set | Design-time item capacity. Defaults to 10,000; valid range is 1 through 1,000,000. **Can throw:** setting a value outside the range or below the current count, or reading or setting after `Dispose`, can stop the automation. Use `SetMaximumItems` and `GetMaximumItems` for a `false` result instead. **Has limits.** |

### StackUtils: Configuration

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetMaximumItems`](docs/stackutils/Documentation/Configuration.md#maximumitems-setmaximumitems-getmaximumitems) | maximumItems | – | Sets runtime capacity; it cannot be outside 1 through 1,000,000 or below the current count. **Has limits.** |

### StackUtils: Push

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`PushText`](docs/stackutils/Documentation/Push.md#pushtext) | value | – | Pushes text. Empty text is allowed; null is rejected. **Has limits.** |
| [`PushJson`](docs/stackutils/Documentation/Push.md#pushjson) | valueJson | – | Validates and pushes any JSON value while preserving its raw text. **Has limits.** |
| [`PushFileReference`](docs/stackutils/Documentation/Push.md#pushfilereference) | filePath | absolutePath | Pushes an existing file's normalized absolute path without copying or owning it. A link that you name is accepted. **Has limits.** |
| [`PushJsonArray`](docs/stackutils/Documentation/Push.md#pushjsonarray) | jsonArray | pushedCount | Pushes every array element in array order as a JSON item. Atomic. **Has limits.** |
| [`PushLines`](docs/stackutils/Documentation/Push.md#pushlines) | text | pushedCount | Pushes every non-empty line in source order. Atomic. **Has limits.** |
| [`PushFileReferences`](docs/stackutils/Documentation/Push.md#pushfilereferences) | directoryPath, searchPattern, recursive | pushedCount | Pushes matching paths sorted by absolute path. `searchPattern` has no directory part, and links are skipped. Atomic. **Has limits.** |

### StackUtils: Read

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryPeek`](docs/stackutils/Documentation/Read.md#trypeek) | – | itemAvailable, itemKind, value | Returns the next item without removing it. Empty is successful with `itemAvailable` = `false`. **Has limits.** |

### StackUtils: Remove

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryPop`](docs/stackutils/Documentation/Remove.md#trypop) | – | itemAvailable, itemKind, value | Immediately removes and returns the next item. Empty is successful with `itemAvailable` = `false`. **Has limits.** |
| [`Clear`](docs/stackutils/Documentation/Remove.md#clear) | – | removedCount | Removes every item and returns the number removed. **Has limits.** |

### StackUtils: Query

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetCount`](docs/stackutils/Documentation/Configuration.md#getcount) | – | count | Returns the current item count. **Has limits.** |
| [`GetMaximumItems`](docs/stackutils/Documentation/Configuration.md#maximumitems-setmaximumitems-getmaximumitems) | – | maximumItems | Returns capacity through automation-friendly output ports. **Has limits.** |
| [`GetSnapshotJson`](docs/stackutils/Documentation/Configuration.md#getsnapshotjson) | – | snapshotJson | Returns items in next-to-pop order as `{ "kind": "...", "value": "..." }` objects. **Has limits.** |

## StateMachineUtils

Models a process as states, triggers and guarded transitions, with an event on each state change. It can save its run and go on after a crash.

**Namespace:** `StateMachineAutomation` | **Assembly:** `StateMachineAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/statemachineutils/README.md) · [Examples and limits](docs/statemachineutils/Documentation/README.md)

**`true` from `Fire` and `FireSimple` does not always mean that the trigger fired.** Text in `message` then says why it was declined.

**Jump to:** [Properties](#statemachineutils-properties) · [Events](#statemachineutils-events) · [Definition](#statemachineutils-definition) · [Run](#statemachineutils-run) · [Query](#statemachineutils-query) · [Context](#statemachineutils-context) · [Persistence](#statemachineutils-persistence)

### StateMachineUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`CurrentState`](docs/statemachineutils/Documentation/Properties.md#currentstate-isfinished-machinename) | text | read-only | The current state. Empty before the machine is started. **Has limits.** |
| [`IsFinished`](docs/statemachineutils/Documentation/Properties.md#currentstate-isfinished-machinename) | true/false | read-only | `true` when the machine was started and has reached a final state. **Has limits.** |
| [`MachineName`](docs/statemachineutils/Documentation/Properties.md#currentstate-isfinished-machinename) | text | read-only | The `name` from the loaded definition, or empty. **Has limits.** |
| [`MaximumHistoryEntries`](docs/statemachineutils/Documentation/Properties.md#maximumhistoryentries-setmaximumhistoryentries) | number | can be set | How many history entries are kept: 1 to 10,000, 100 when not set. The oldest go first. **Can throw:** setting a number outside the range stops the automation. Use `SetMaximumHistoryEntries`: it returns `false` instead. **Has limits.** |

### StateMachineUtils: Events

| Event | When | Data that it carries |
|---|---|---|
| [`StateExited`](docs/statemachineutils/Documentation/Events.md#stateexited) | The machine leaves a state. Comes before `TransitionFired` and `StateEntered`. **Has limits.** | PreviousState, NewState, Trigger, ElapsedMs |
| [`TransitionFired`](docs/statemachineutils/Documentation/Events.md#transitionfired) | Once for each transition that worked. | PreviousState, NewState, Trigger |
| [`StateEntered`](docs/statemachineutils/Documentation/Events.md#stateentered) | The machine enters a state, also the first one on `Start` or `Reset`. | PreviousState, NewState, Trigger |
| [`MachineFinished`](docs/statemachineutils/Documentation/Events.md#machinefinished) | After `StateEntered`, when the new state is final. | PreviousState, NewState, Trigger |
| [`TransitionRejected`](docs/statemachineutils/Documentation/Events.md#transitionrejected) | A trigger was declined: `NoTransition`, `GuardFailed`, `Finished` or `NotStarted`. **Has limits.** | State, Trigger, Reason, Detail |

### StateMachineUtils: Definition

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`LoadDefinitionJson`](docs/statemachineutils/Documentation/Definition.md#loaddefinitionjson) | definitionJson | – | Checks and loads a JSON definition. It replaces the current one and stops the machine; the context is kept. An invalid definition is rejected whole. **Has limits.** |
| [`ValidateDefinitionJson`](docs/statemachineutils/Documentation/Definition.md#validatedefinitionjson) | definitionJson | reportJson | Checks a definition without loading it. **`true` means that the check ran:** the report says if the definition is valid, with its errors and warnings. **Has limits.** |
| [`GetDefinitionJson`](docs/statemachineutils/Documentation/Definition.md#getdefinitionjson) | – | definitionJson | Gives the current definition as JSON. |
| [`AddState`](docs/statemachineutils/Documentation/Definition.md#addstate) | name [isFinal = false] | – | Adds a state. **Has limits.** |
| [`SetInitialState`](docs/statemachineutils/Documentation/Definition.md#setinitialstate) | name | – | Sets the state that the machine enters on `Start`. **Has limits.** |
| [`AddTransition`](docs/statemachineutils/Documentation/Definition.md#addtransition) | fromState, trigger, toState [guardKey = null] [guardOp = GuardOperator.None] [guardValue = null] | – | Adds a transition, with one guard if you want. Use JSON for several guards on one transition. **Has limits.** |
| [`AddTransitionSimple`](docs/statemachineutils/Documentation/Definition.md#addtransitionsimple) | fromState, trigger, toState | – | Adds a transition without a guard. Use `AddTransition` when it needs one. **Has limits.** |
| [`ClearDefinition`](docs/statemachineutils/Documentation/Definition.md#cleardefinition) | – | – | Removes the whole definition and stops the machine. The context is kept. **Has limits.** |

### StateMachineUtils: Run

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Start`](docs/statemachineutils/Documentation/Running.md#start) | – | currentState | Checks the definition and enters the initial state. Raises `StateEntered`. Refused when already started. **Has limits.** |
| [`Reset`](docs/statemachineutils/Documentation/Running.md#reset) | clearContext | currentState | Goes back to the initial state and clears the history. Also starts a machine that was not started. Raises `StateEntered`. **Has limits.** |
| [`Fire`](docs/statemachineutils/Documentation/Running.md#fire) | trigger | newState | Fires a trigger. **`true` with text in `message` means that the trigger was declined**: `NoTransition`, `GuardFailed`, `Finished`, `NotStarted` or `ReentrancyLimit`. `true` with an empty `message` means that it fired. **Has limits.** |
| [`FireSimple`](docs/statemachineutils/Documentation/Running.md#firesimple) | trigger | – | The same as `Fire`, without `newState`. **`true` with text in `message` means that the trigger was declined.** **Has limits.** |
| [`CanFire`](docs/statemachineutils/Documentation/Running.md#canfire) | trigger | canFire, rejectionReason | Tells if a trigger would fire right now. It fires nothing and raises no events. |

### StateMachineUtils: Query

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetCurrentState`](docs/statemachineutils/Documentation/Running.md#getcurrentstate) | – | currentState | Gives the current state. Empty before `Start`. |
| [`IsStarted`](docs/statemachineutils/Documentation/Running.md#isstarted) | – | isStarted | Tells if the machine was started. |
| [`IsInFinalState`](docs/statemachineutils/Documentation/Running.md#isinfinalstate) | – | isFinal | Tells if the machine has reached a final state. |
| [`GetAvailableTriggersDelimited`](docs/statemachineutils/Documentation/Running.md#getavailabletriggersdelimited-getavailabletriggersjson) | [delimiter = ","] | triggers | Gives the triggers that would fire right now, with a delimiter between them. Guards are tested. **Has limits.** |
| [`GetAvailableTriggersJson`](docs/statemachineutils/Documentation/Running.md#getavailabletriggersdelimited-getavailabletriggersjson) | – | json | Gives the same triggers as a JSON array. **Has limits.** |
| [`GetSecondsInState`](docs/statemachineutils/Documentation/Running.md#getsecondsinstate) | – | seconds | Gives the seconds since the machine entered the current state. Call it from time to time to find a stuck step. **Has limits.** |
| [`GetHistoryJson`](docs/statemachineutils/Documentation/Running.md#gethistoryjson) | [maxEntries = 100] | json | Gives the most recent history entries, the oldest first: `{seq, utc, kind, trigger, from, to, reason, detail}`. **Has limits.** |
| [`SetMaximumHistoryEntries`](docs/statemachineutils/Documentation/Properties.md#maximumhistoryentries-setmaximumhistoryentries) | maximumEntries | – | Sets `MaximumHistoryEntries`, and returns `false` where the property throws. **Has limits.** |

### StateMachineUtils: Context

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetContext`](docs/statemachineutils/Documentation/Context.md#setcontext) | key, value | – | Sets a text value that guards can test. Put no secrets in it. **Has limits.** |
| [`GetContext`](docs/statemachineutils/Documentation/Context.md#getcontext) | key | exists, value | Reads a value. A missing key is `true`, with `exists` = `false`. |
| [`RemoveContext`](docs/statemachineutils/Documentation/Context.md#removecontext) | key | removed | Removes a key. A missing key is `true`, with `removed` = `false`. **Has limits.** |
| [`ClearContext`](docs/statemachineutils/Documentation/Context.md#clearcontext) | – | – | Removes every key. **Has limits.** |
| [`GetContextJson`](docs/statemachineutils/Documentation/Context.md#getcontextjson) | – | json | Gives the whole context as a JSON object, with the keys sorted. |

### StateMachineUtils: Persistence

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`EnablePersistence`](docs/statemachineutils/Documentation/Persistence.md#enablepersistence) | machineName | statePath, restored | Saves state, context and history on disk, and restores a saved run. Call it after loading the definition and **before** `Start`. The context is saved as plain text: put no passwords or other secrets in it. **Has limits.** |
| [`DisablePersistence`](docs/statemachineutils/Documentation/Persistence.md#disablepersistence) | – | – | Stops saving, and releases the saved run for another owner. The saved file is kept. |
| [`DiscardPersistedState`](docs/statemachineutils/Documentation/Persistence.md#discardpersistedstate) | machineName | discarded | Deletes the saved run of a machine. When there is none, the result is `true`, with `discarded` = `false`. **Has limits.** |

## TerminalUtils

Reads the screen of a console program and types into it, also when its window is minimized or behind other windows. For programs whose text normal UI automation cannot see well.

**Namespace:** `TerminalAutomation` | **Assembly:** `TerminalAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/terminalutils/README.md) · [Examples and limits](docs/terminalutils/Documentation/README.md)

**If somebody closes the target window during a call, Windows ends the robot too.** The component cannot prevent it. This is true for every method except `StartConsoleProcess`, and a wait with many polls has the most risk. Read [Before you use it](docs/terminalutils/README.md#before-you-use-it) first: it also says what to do with text from outside, and with secrets.

`processId` is the ID from `StartConsoleProcess`, or that of another console program. Only the visible part of the window is read.

**Jump to:** [Attach Lifecycle](#terminalutils-attach-lifecycle) · [Read — Screen Buffer](#terminalutils-read--screen-buffer) · [Capture — Plain Text](#terminalutils-capture--plain-text) · [Wait — Prompt / Text Pattern](#terminalutils-wait--prompt--text-pattern) · [Detect — Screen Change](#terminalutils-detect--screen-change) · [Write — Console Input](#terminalutils-write--console-input)

### TerminalUtils: Attach Lifecycle

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsConsoleAttachable`](docs/terminalutils/Documentation/StartAndAttach.md#isconsoleattachable) | processId | attachable | Checks once if the other methods can use the console of a process. **`true` means only that the check ran:** the answer is in `attachable`, and when it is `false`, `message` says why. `false` means that there is no answer, and `message` says why. **Has limits.** |
| [`StartConsoleProcess`](docs/terminalutils/Documentation/StartAndAttach.md#startconsoleprocess) | fileName, arguments, workingDirectory | processId | Starts a program in a console window of its own. Give the full path. It returns before the console is ready: wait for the prompt with `WaitForScreenText`. **Has limits.** |

### TerminalUtils: Read — Screen Buffer

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetCursorPosition`](docs/terminalutils/Documentation/ReadAndCapture.md#getcursorposition) | processId | row, column | Gives the row and the column of the cursor in the visible part of the window. Both start at 0. **Has limits.** |
| [`ReadScreenRowsJson`](docs/terminalutils/Documentation/ReadAndCapture.md#readscreenrowsjson) | processId | json | Gives the visible rows as JSON, each with its text and its columns. The columns are a guess: they are split at 2 or more spaces. The JSON can contain a password that is on the screen. **Has limits.** |

### TerminalUtils: Capture — Plain Text

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`CaptureScreenText`](docs/terminalutils/Documentation/ReadAndCapture.md#capturescreentext) | processId, preserveAnsi | text | Gives the visible text, one line for each row, and with `preserveAnsi` also color codes. The text can contain a password that is on the screen. **Has limits.** |

### TerminalUtils: Wait — Prompt / Text Pattern

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForScreenText`](docs/terminalutils/Documentation/WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple) | processId, pattern, useRegex, timeoutMs, pollIntervalMs | timedOut | Waits until a text is on the screen, or matches a regular expression. `true` means that it is there. **After `false`, `timedOut` says if the time ran out or an error ended the wait:** `message` has text for both. **Has limits.** |
| [`WaitForScreenTextSimple`](docs/terminalutils/Documentation/WaitAndDetectChange.md#waitforscreentext-waitforscreentextsimple) | processId, pattern, useRegex, timeoutMs, pollIntervalMs | – | The same, without `timedOut`. `true` means that the text is there. **`false` is a timeout or an error, and you cannot tell which:** `message` has text for both. **Has limits.** |

### TerminalUtils: Detect — Screen Change

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForScreenChange`](docs/terminalutils/Documentation/WaitAndDetectChange.md#waitforscreenchange-waitforscreenchangesimple) | processId, timeoutMs, pollIntervalMs | changed, timedOut | Waits until the visible text is different from the start of the call. `true` means that it changed. **After `false`, `timedOut` says if the time ran out or an error ended the wait:** `message` has text for both. **Has limits.** |
| [`WaitForScreenChangeSimple`](docs/terminalutils/Documentation/WaitAndDetectChange.md#waitforscreenchange-waitforscreenchangesimple) | processId, timeoutMs, pollIntervalMs | – | The same, without `changed` and `timedOut`. `true` means that the text changed. **`false` is a timeout or an error, and you cannot tell which:** `message` has text for both. **Has limits.** |

### TerminalUtils: Write — Console Input

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WriteText`](docs/terminalutils/Documentation/WriteInput.md#writetext) | processId, text | – | Types a text, without Enter after it. A line break in the text submits the line: for text from outside, use `WriteTextWithoutControls`. **`false` does not always mean that nothing was typed.** **Has limits.** |
| [`WriteTextWithoutControls`](docs/terminalutils/Documentation/WriteInput.md#writetextwithoutcontrols) | processId, text | – | The same, but refuses a text with a control character, such as a line break, a tab or Esc. Use it for each value that the automation did not make itself. It does not make a value safe for a shell. **`false` does not always mean that nothing was typed.** **Has limits.** |
| [`WriteLine`](docs/terminalutils/Documentation/WriteInput.md#writeline) | processId, text | – | Types a text and presses Enter. `true` means that the keys were sent, not that a command ran. It does not check the text. **`false` does not always mean that nothing was typed.** **Has limits.** |

## TextExtractUtils

Extracts labelled, typed fields (invoice numbers, totals, dates, IBANs) and fixed-width tables from email, OCR or screen text without writing regular expressions, with OCR-tolerant labels, exact culture-independent values and a reason for every field it cannot read.

**Namespace:** `TextExtractAutomation` | **Assembly:** `TextExtractAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/textextractutils/README.md) · [Examples and limits](docs/textextractutils/Documentation/README.md)

**The sender controls the whole text, also the labels.** The component checks the form of a value, not whether it is true. Before a payment, compare the IBAN with your supplier record and the amount with the order: see [Text from outside](docs/textextractutils/Documentation/Labels.md#text-from-outside).

**`raw`, and the `value` of a `Text` field, can hold formulas for Excel and invisible characters.** More in [Notes & Caveats](docs/textextractutils/README.md#notes--caveats).

`type` decides what a valid value is, such as `Amount`, `Date` or `Iban`. `decimalStyle` is `DotDecimal` (1,234.56) or `CommaDecimal` (1.234,56), and it is never guessed.

**Jump to:** [Template](#textextractutils-template) · [Run](#textextractutils-run) · [Results](#textextractutils-results)

### TextExtractUtils: Template

A method that changes the template discards the results of the last extraction.

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ClearTemplate`](docs/textextractutils/Documentation/Template.md#cleartemplate) | – | – | Removes every field and table, and goes back to the default limits. **Has limits.** |
| [`AddLabelFieldSimple`](docs/textextractutils/Documentation/Template.md#addlabelfieldsimple-addlabelfield) | name, labels, type | – | Adds a required field with its value after a label on the same line. Separate the labels with `\|`, such as `Invoice No\|Invoice Number`. Numbers are read as 1,234.56 and dates as `yyyy-MM-dd`. **Has limits.** |
| [`AddLabelField`](docs/textextractutils/Documentation/Template.md#addlabelfieldsimple-addlabelfield) | name, labels, position, type, decimalStyle, dateFormats, required, occurrence | – | Adds a field with every option: where the value is, how numbers and dates are written, if it is required, and what to do when a label is there more than once. Separate the labels, and the date formats, with `\|`. **Has limits.** |
| [`AddPatternField`](docs/textextractutils/Documentation/Template.md#addpatternfield) | name, pattern, type, decimalStyle, dateFormats | – | Adds a required field that is found by a regular expression with a group named `value`, for text that has no stable label. **Your pattern decides where the value ends.** A slow pattern is stopped. **Has limits.** |
| [`AddTableColumn`](docs/textextractutils/Documentation/Template.md#addtablecolumn) | table, header, type, decimalStyle, dateFormats | – | Adds a column to a table: rows under a header line. A new table name makes a new table. **Has limits.** |
| [`LoadTemplateJson`](docs/textextractutils/Documentation/Template.md#loadtemplatejson) | templateJson | – | Replaces the whole template with one from JSON. With any problem, the template from before stays. **Has limits.** |
| [`GetTemplateJson`](docs/textextractutils/Documentation/Template.md#gettemplatejson) | – | templateJson | Gives the current template as JSON, to save and load again. |
| [`ValidateTemplateJson`](docs/textextractutils/Documentation/Template.md#validatetemplatejson) | templateJson | errorCount, reportJson | Checks a template without loading it. **`true` means only that the check ran:** the template is valid when `errorCount` is 0 too. **Has limits.** |
| [`ConfigureLimits`](docs/textextractutils/Documentation/Template.md#configurelimits) | maximumTextCharacters | – | Sets how long the text may be: 1,000,000 characters when not set, 10,000,000 at most. A longer text is refused whole. **Has limits.** |

### TextExtractUtils: Run

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ExtractFromText`](docs/textextractutils/Documentation/Results.md#extractfromtext) | text | foundCount, missingRequiredCount | Looks for every field and table of the template in a text. **`true` means that the extraction ran, also when nothing was found.** `missingRequiredCount` is the number of required fields that were not found; it does not count tables, and it is also 0 when the result is `false`. **Has limits.** |

### TextExtractUtils: Results

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetField`](docs/textextractutils/Documentation/Results.md#getfield) | name | found, value, raw, reason, lineNumber | Reads one field. `value` is normalized, and `raw` is the text as it was. When `found` is `false`, `reason` is a fixed code such as `MissingLabel` or `InvalidValue`. **A value that was found has the right form, but it can be false.** **Has limits.** |
| [`GetResultJson`](docs/textextractutils/Documentation/Results.md#getresultjson) | – | resultJson | Gives every field and table as JSON, also the label that matched, the currency, and why a table has no rows. **It has data from the text.** **Has limits.** |
| [`ResetFieldCursor`](docs/textextractutils/Documentation/Results.md#resetfieldcursor-tryreadnextfield) | – | – | Starts `TryReadNextField` again at the first field. **Has limits.** |
| [`TryReadNextField`](docs/textextractutils/Documentation/Results.md#resetfieldcursor-tryreadnextfield) | – | hasItem, name, value, raw, reason, lineNumber | Reads the next field, in the order of the template. `hasItem` is `false` when there are no more. `reason` is null when the field was found. **Has limits.** |
| [`TryReadNextRow`](docs/textextractutils/Documentation/Results.md#tryreadnextrow-getrowvalue) | table | hasItem, rowNumber, rowJson | Reads the next row of a table. `hasItem` is `false` when there are no more, and also when the table was not found. **A table can end before its last row, without a reason.** **Has limits.** |
| [`GetRowValue`](docs/textextractutils/Documentation/Results.md#tryreadnextrow-getrowvalue) | column | found, value, raw, reason | Reads one cell of the row that `TryReadNextRow` gave last. `column` is the header above it. **Has limits.** |
| [`ClearResults`](docs/textextractutils/Documentation/Results.md#clearresults) | – | – | Removes the results of the last extraction. It also returns `true` when there are none. |

## UIAutomationUtils

Finds controls, reads their state and acts on them through Windows UI Automation.

**Namespace:** `UIAutomation` | **Assembly:** `UIAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/uiautomationutils/README.md) · [Examples and limits](docs/uiautomationutils/Documentation/README.md) · [Safe use: other programs and web pages](docs/uiautomationutils/README.md#safe-use-other-programs-and-web-pages)

The state queries (such as `IsEnabled`) return the answer itself. `querySucceeded` or `message` says if the query failed.

**Jump to:** [Find](#uiautomationutils-find) · [One-Shot (Window-Handle-Scoped)](#uiautomationutils-one-shot-window-handle-scoped) · [Properties](#uiautomationutils-properties) · [Actions](#uiautomationutils-actions) · [Wait](#uiautomationutils-wait) · [Visual](#uiautomationutils-visual)

### UIAutomationUtils: Find

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetRootElement`](docs/uiautomationutils/Documentation/Find.md#getrootelement) | – | returns an element or `null`, **no message** | Gets the desktop root element, or null on failure. **Has limits.** |
| [`FromWindowHandle`](docs/uiautomationutils/Documentation/Find.md#fromwindowhandle) | hWnd | returns an element or `null`, **no message** | Gets the UI Automation element for a window handle, or null on failure. **Has limits.** |
| [`FromPoint`](docs/uiautomationutils/Documentation/Find.md#frompoint) | x, y | returns an element or `null`, **no message** | Gets the UI Automation element at a screen point, or null on failure. **Has limits.** |
| [`FindByAutomationId`](docs/uiautomationutils/Documentation/Find.md#findbyautomationid) | parent, automationId [descendantsOnly = true] | element | Finds a descendant (or child) element by its AutomationId. A miss returns `false` without a message. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds. **Has limits.** |
| [`FindByName`](docs/uiautomationutils/Documentation/Find.md#findbyname) | parent, name [exactMatch = true] [descendantsOnly = true] | element | Finds a descendant (or child) element by its Name (exact or substring match). A miss returns `false` without a message. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds. **Has limits.** |
| [`FindByClassName`](docs/uiautomationutils/Documentation/Find.md#findbyclassname) | parent, className [descendantsOnly = true] | element | Finds a descendant (or child) element by its window class name. A miss returns `false` without a message. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds. **Has limits.** |
| [`FindByControlType`](docs/uiautomationutils/Documentation/Find.md#findbycontroltype) | parent, controlType [descendantsOnly = true] | element | Finds the first descendant (or child) element of the given control type. A miss returns `false` without a message. This does not prove the element is absent. Windows can omit a hung part of the target after about 15 seconds. **Has limits.** |
| [`FindAllByControlType`](docs/uiautomationutils/Documentation/Find.md#findallbycontroltype) | parent, controlType [descendantsOnly = true] | elements | Finds every descendant (or child) element of the given control type. **Has limits.** |
| [`GetChildren`](docs/uiautomationutils/Documentation/Find.md#getchildren) | parent | children | Gets all immediate children of an element. **Has limits.** |
| [`GetElementCount`](docs/uiautomationutils/Documentation/Find.md#getelementcount) | elements | count | Counts the elements in a result list for an indexed loop. |
| [`GetElementAt`](docs/uiautomationutils/Documentation/Find.md#getelementat) | elements, index | element | Reads the element at a zero-based index in a result list. |
| [`GetChildrenSummaryJson`](docs/uiautomationutils/Documentation/Find.md#getchildrensummaryjson) | parent | json | Lists each immediate child’s name, AutomationId, class, control type and bounds as JSON. **Has limits.** |
| [`GetDescendantsSummaryJson`](docs/uiautomationutils/Documentation/Find.md#getdescendantssummaryjson) | parent [maxDepth = 5] [maxNodes = 500] | json, truncated | Describes the subtree as JSON with a nested `children` array for each node. **Has limits.** |

### UIAutomationUtils: One-Shot (Window-Handle-Scoped)

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetChildrenFromWindowHandle`](docs/uiautomationutils/Documentation/OneShot.md#getchildrenfromwindowhandle) | hWnd | children | Gets all immediate children of a top-level window from its handle, in one call - `FromWindowHandle` + `GetChildren` without the intermediate proxy. **Has limits.** |
| [`GetChildrenSummaryJsonFromWindowHandle`](docs/uiautomationutils/Documentation/OneShot.md#getchildrensummaryjsonfromwindowhandle) | hWnd | json | Lists the window’s immediate children and their names, IDs, classes, control types and bounds as JSON. **Has limits.** |
| [`GetDescendantsSummaryJsonFromWindowHandle`](docs/uiautomationutils/Documentation/OneShot.md#getdescendantssummaryjsonfromwindowhandle) | hWnd [maxDepth = 5] [maxNodes = 500] | json, truncated | Describes a window’s subtree as JSON with nested `children` arrays. **Has limits.** |
| [`InvokeByAutomationId`](docs/uiautomationutils/Documentation/OneShot.md#invokebyautomationid) | hWnd, automationId [descendantsOnly = true] | – | Finds a descendant of a window by AutomationId and invokes it, in one call. **Has limits.** |
| [`SetValueByAutomationId`](docs/uiautomationutils/Documentation/OneShot.md#setvaluebyautomationid) | hWnd, automationId, value [descendantsOnly = true] | – | Finds a descendant of a window by AutomationId and sets its value, in one call. **Has limits.** |
| [`GetValueByAutomationId`](docs/uiautomationutils/Documentation/OneShot.md#getvaluebyautomationid) | hWnd, automationId [descendantsOnly = true] | value | Finds a descendant of a window by AutomationId and gets its value, in one call. **Has limits.** |
| [`InvokeByName`](docs/uiautomationutils/Documentation/OneShot.md#invokebyname) | hWnd, name [exactMatch = true] [descendantsOnly = true] | – | Finds a descendant of a window by its visible name and invokes it (e.g. clicks a button), in one call - for when only the control's on-screen text, not an AutomationId, is known. **Has limits.** |
| [`SetValueByName`](docs/uiautomationutils/Documentation/OneShot.md#setvaluebyname) | hWnd, name, value [exactMatch = true] [descendantsOnly = true] | – | Finds a descendant of a window by its visible name and sets its value, in one call. **Has limits.** |
| [`GetValueByName`](docs/uiautomationutils/Documentation/OneShot.md#getvaluebyname) | hWnd, name [exactMatch = true] [descendantsOnly = true] | value | Finds a descendant of a window by its visible name and gets its value, in one call. **Has limits.** |
| [`SelectListItemByName`](docs/uiautomationutils/Documentation/OneShot.md#selectlistitembyname) | hWnd, containerName, itemName [exactMatch = true] [descendantsOnly = true] | – | Finds a combo box/list box/tree by name, expands it if needed, then finds and selects an item within it by name, in one call. **Has limits.** |
| [`ToggleByName`](docs/uiautomationutils/Documentation/OneShot.md#togglebyname) | hWnd, name [exactMatch = true] [descendantsOnly = true] | – | Finds a descendant of a window by its visible name and toggles it (e.g. checks/unchecks a checkbox), in one call. **Has limits.** |
| [`SelectByName`](docs/uiautomationutils/Documentation/OneShot.md#selectbyname) | hWnd, name [exactMatch = true] [descendantsOnly = true] | – | Finds a descendant of a window by its visible name and selects it (e.g. switches to a tab, picks a radio button), in one call - use `SelectListItemByName` instead when the target needs a separate container name to find. **Has limits.** |
| [`IsToggledByName`](docs/uiautomationutils/Documentation/OneShot.md#istoggledbyname) | hWnd, name [exactMatch = true] [descendantsOnly = true] | – | Reports whether the first matching control is toggled on. `message` contains text on failure. **Has limits.** |
| [`IsSelectedByName`](docs/uiautomationutils/Documentation/OneShot.md#isselectedbyname) | hWnd, name [exactMatch = true] [descendantsOnly = true] | – | Reports whether the first matching control is selected. `message` contains text on failure. **Has limits.** |
| [`IsEnabledByName`](docs/uiautomationutils/Documentation/OneShot.md#isenabledbyname) | hWnd, name [exactMatch = true] [descendantsOnly = true] | – | Reports whether the first matching control is enabled. `message` contains text on failure. **Has limits.** |

### UIAutomationUtils: Properties

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetName`](docs/uiautomationutils/Documentation/Properties.md#getname) | element | name | Gets an element's Name property. **Has limits.** |
| [`GetAutomationId`](docs/uiautomationutils/Documentation/Properties.md#getautomationid) | element | automationId | Gets an element's AutomationId property. **Has limits.** |
| [`GetClassName`](docs/uiautomationutils/Documentation/Properties.md#getclassname) | element | className | Gets an element's window class name. **Has limits.** |
| [`GetControlTypeName`](docs/uiautomationutils/Documentation/Properties.md#getcontroltypename) | element | controlTypeName | Reads a friendly control type such as `Button`. **Has limits.** |
| [`GetBoundingRectangleAsRectangle`](docs/uiautomationutils/Documentation/Properties.md#getboundingrectangleasrectangle) | element | bounds | Reads the element’s screen bounds as a rectangle. **Has limits.** |
| [`GetBoundingRectangle`](docs/uiautomationutils/Documentation/Properties.md#getboundingrectangle) | element | left, top, width, height | Reads screen bounds as four numbers for designers without a `Rectangle` proxy. **Has limits.** |
| [`IsEnabledSimple`](docs/uiautomationutils/Documentation/Properties.md#isenabledsimple) | element | – | Reports whether the element is enabled. `message` contains text on failure. **Has limits.** |
| [`IsEnabled`](docs/uiautomationutils/Documentation/Properties.md#isenabled) | element | querySucceeded | Reports whether the element is enabled. `querySucceeded` is `false` on failure. **Has limits.** |
| [`IsOffscreenSimple`](docs/uiautomationutils/Documentation/Properties.md#isoffscreensimple) | element | – | Reports whether the element is offscreen. `message` contains text on failure. **Has limits.** |
| [`IsOffscreen`](docs/uiautomationutils/Documentation/Properties.md#isoffscreen) | element | querySucceeded | Reports whether the element is offscreen. `querySucceeded` is `false` on failure. **Has limits.** |
| [`IsElementAvailable`](docs/uiautomationutils/Documentation/Properties.md#iselementavailable) | element | returns `true` when available, **no message** | Returns `true` when the element is still available (its underlying UI hasn't gone away). **Has limits.** |

### UIAutomationUtils: Actions

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Invoke`](docs/uiautomationutils/Documentation/Actions.md#invoke) | element | – | Invokes an element (click-equivalent for buttons/menu items) via InvokePattern. **Has limits.** |
| [`SetValue`](docs/uiautomationutils/Documentation/Actions.md#setvalue) | element, value | – | Sets an element's value via ValuePattern. **Has limits.** |
| [`GetValue`](docs/uiautomationutils/Documentation/Actions.md#getvalue) | element | value | Gets an element's value via ValuePattern. **Has limits.** |
| [`Toggle`](docs/uiautomationutils/Documentation/Actions.md#toggle) | element | – | Toggles an element (e.g. a checkbox) via TogglePattern. **Has limits.** |
| [`IsToggledSimple`](docs/uiautomationutils/Documentation/Actions.md#istoggledsimple) | element | – | Reports whether the element is toggled on. `message` contains text on failure. **Has limits.** |
| [`IsToggled`](docs/uiautomationutils/Documentation/Actions.md#istoggled) | element | querySucceeded | Reports whether the element is toggled on. `querySucceeded` is `false` on failure. **Has limits.** |
| [`Expand`](docs/uiautomationutils/Documentation/Actions.md#expand) | element | – | Expands an element (e.g. a combo box or tree node) via ExpandCollapsePattern. **Has limits.** |
| [`Collapse`](docs/uiautomationutils/Documentation/Actions.md#collapse) | element | – | Collapses an element via ExpandCollapsePattern. **Has limits.** |
| [`Select`](docs/uiautomationutils/Documentation/Actions.md#select) | element | – | Selects an element (e.g. a list item) via SelectionItemPattern. **Has limits.** |
| [`IsSelectedSimple`](docs/uiautomationutils/Documentation/Actions.md#isselectedsimple) | element | – | Reports whether the element is selected. `message` contains text on failure. **Has limits.** |
| [`IsSelected`](docs/uiautomationutils/Documentation/Actions.md#isselected) | element | querySucceeded | Reports whether the element is selected. `querySucceeded` is `false` on failure. **Has limits.** |

### UIAutomationUtils: Wait

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForElementByAutomationIdSimple`](docs/uiautomationutils/Documentation/Wait.md#waitforelementbyautomationidsimple) | parent, automationId, timeoutMs, pollIntervalMs | element | Waits for a descendant with the requested AutomationId. **Has limits.** |
| [`WaitForElementByAutomationId`](docs/uiautomationutils/Documentation/Wait.md#waitforelementbyautomationid) | parent, automationId, timeoutMs, pollIntervalMs | element, timedOut | Waits for a descendant with the requested AutomationId. **Has limits.** |
| [`WaitForElementByNameSimple`](docs/uiautomationutils/Documentation/Wait.md#waitforelementbynamesimple) | parent, name, exactMatch, timeoutMs, pollIntervalMs | element | Waits for a descendant with the requested name. **Has limits.** |
| [`WaitForElementByName`](docs/uiautomationutils/Documentation/Wait.md#waitforelementbyname) | parent, name, exactMatch, timeoutMs, pollIntervalMs | element, timedOut | Waits for a descendant with the requested name. **Has limits.** |

### UIAutomationUtils: Visual

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`HighlightElement`](docs/uiautomationutils/Documentation/Visual.md#highlightelement) | element [flashes = 3] [flashMs = 200] [lineWidth = 3] [colorRef = 0x0000FF]<br>**or** element, red, green, blue [flashes = 3] [flashMs = 200] [lineWidth = 3]<br>**or** element, color [flashes = 3] [flashMs = 200] [lineWidth = 3] | – | Flashes an inverting rectangle around an element to visually confirm which on-screen element it corresponds to. **Has limits.** |

## ValueStoreUtils

Provides an instance-local, freeform key/value bag for passing loosely-typed data (screen-scrape results, business-object fields, config values) between RPA automation steps, with forgiving typed conversion and dot-notation access into JSON-shaped values.

**Namespace:** `ValueStoreAutomation` | **Assembly:** `ValueStoreAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/valuestoreutils/README.md) · [Examples and limits](docs/valuestoreutils/Documentation/README.md)

**20 methods do not say why there is no value.** The `Get...` and `GetPath...` methods then give `defaultValue`, and the `TryGet...` methods for one type give `false`. After `Dispose` they do the same. [Normal negative vs. operational failure](docs/valuestoreutils/README.md#normal-negative-vs-operational-failure) says why.

**Jump to:** [Properties](#valuestoreutils-properties) · [Core](#valuestoreutils-core) · [Set](#valuestoreutils-set) · [Get (default-on-failure)](#valuestoreutils-get-default-on-failure) · [Try Get](#valuestoreutils-try-get) · [Helpers](#valuestoreutils-helpers) · [Path](#valuestoreutils-path) · [Json](#valuestoreutils-json)

### ValueStoreUtils: Properties

| Property | Type | Read or set | What it is |
|---|---|---|---|
| [`CaseSensitiveKeys`](docs/valuestoreutils/Documentation/Configuration.md#casesensitivekeys) | true/false | can be set | Tells if `Name` and `name` are two different keys. `false` when not set. **A change from `true` to `false` can lose entries:** keys that differ only in case become one entry, without a message. **Can throw:** reading or setting it after `Dispose` stops the automation. **Has limits.** |
| [`MaximumInputCharacters`](docs/valuestoreutils/Documentation/Configuration.md#maximuminputcharacters) | number | can be set | The longest JSON text that `SetJson`, `Merge` and `TryLoadFromJson` read, in characters. 10,000,000 when not set or `0`; a negative number means no limit. **Has limits.** |

### ValueStoreUtils: Core

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetValue`](docs/valuestoreutils/Documentation/Core.md#setvalue) | key, value | – | Sets a value of any type for a key. It makes the key, or replaces the value. Refuses NaN and Infinity. **Has limits.** |
| [`TryGetValue`](docs/valuestoreutils/Documentation/Core.md#trygetvalue) | key | found, value | Reads a value as it is. An object is the stored one, not a copy. A missing key is `true`, with `found` = `false`. **Has limits.** |
| [`ContainsKey`](docs/valuestoreutils/Documentation/Core.md#containskey) | key | exists | Tells if a key is there, also when its value is null. |
| [`Remove`](docs/valuestoreutils/Documentation/Core.md#remove) | key | removed | Removes a key and its value. A missing key is `true`, with `removed` = `false`. |
| [`Clear`](docs/valuestoreutils/Documentation/Core.md#clear) | – | removedCount | Removes every entry. **Has limits.** |
| [`GetCount`](docs/valuestoreutils/Documentation/Core.md#getcount) | – | count | Gives the number of entries. |
| [`GetKeysJson`](docs/valuestoreutils/Documentation/Core.md#getkeys-getkeysjson) | – | keysJson | Gives every key as a JSON array. **Has limits.** |
| [`GetKeys`](docs/valuestoreutils/Documentation/Core.md#getkeys-getkeysjson) | – | keys | Gives every key as a list of texts, to go through one by one. **Has limits.** |

### ValueStoreUtils: Set

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetString`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets a text. |
| [`SetInt32`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets a whole number. |
| [`SetInt64`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets a large whole number. |
| [`SetDouble`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets a number with a fraction. Refuses NaN and Infinity. **Has limits.** |
| [`SetDecimal`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets an exact decimal number, such as an amount of money. |
| [`SetBoolean`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets `true` or `false`. |
| [`SetDateTime`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets a date and time. |
| [`SetGuid`](docs/valuestoreutils/Documentation/Set.md#setstring-setint32-setint64-setdouble-setdecimal-setboolean-setdatetime-setguid) | key, value | – | Sets a Guid. |
| [`SetNull`](docs/valuestoreutils/Documentation/Set.md#setnull) | key | – | Makes the value null, and keeps the key. |
| [`SetJson`](docs/valuestoreutils/Documentation/Set.md#setjson) | key, valueJson | – | Checks JSON text and stores it. An object or a list becomes a nested structure, which you can read with a path. **Has limits.** |

### ValueStoreUtils: Get (default-on-failure)

**No message:** a missing key, a null value and a value that cannot be converted all give `defaultValue`. [Why](docs/valuestoreutils/README.md#normal-negative-vs-operational-failure). Use the methods under [Try Get](#valuestoreutils-try-get) to see if there was a value.

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetString`](docs/valuestoreutils/Documentation/Get.md#getstring) | key [defaultValue = null] | returns the text, or `defaultValue`, **no message** | Reads a value as text. Another type is converted. **Has limits.** |
| [`GetInt32`](docs/valuestoreutils/Documentation/Get.md#getint32-getint64-getdouble-getdecimal) | key [defaultValue = 0] | returns the number, or `defaultValue`, **no message** | Reads a whole number, from a number or text. A stored fraction is rounded. **Has limits.** |
| [`GetInt64`](docs/valuestoreutils/Documentation/Get.md#getint32-getint64-getdouble-getdecimal) | key [defaultValue = 0L] | returns the number, or `defaultValue`, **no message** | Reads a large whole number, from a number or text. A stored fraction is rounded. **Has limits.** |
| [`GetDouble`](docs/valuestoreutils/Documentation/Get.md#getint32-getint64-getdouble-getdecimal) | key [defaultValue = 0d] | returns the number, or `defaultValue`, **no message** | Reads a number with a fraction, from a number or text. In text, a comma is accepted only between groups of three digits: `1,5` is refused and `1,234.56` works. `1,500` is 1500, and `1.234` is 1.234. **Has limits.** |
| [`GetDecimal`](docs/valuestoreutils/Documentation/Get.md#getint32-getint64-getdouble-getdecimal) | key [defaultValue = 0m] | returns the number, or `defaultValue`, **no message** | Reads an exact decimal number, from a number or text. In text, a comma is accepted only between groups of three digits: `1,5` is refused and `1,234.56` works. `1,500` is 1500, and `1.234` is 1.234. **Has limits.** |
| [`GetBoolean`](docs/valuestoreutils/Documentation/Get.md#getboolean) | key [defaultValue = false] | returns `true` or `false`, or `defaultValue`, **no message** | Reads a Boolean. Accepts true/false, 1/0 and yes/no/y/n. **Has limits.** |
| [`GetDateTime`](docs/valuestoreutils/Documentation/Get.md#getdatetime) | key [defaultValue = default] [format = null] | returns the date, or `defaultValue`, **no message** | Reads a date and time. With `format`, only text in exactly that format is read. Without it, the month comes first. **Has limits.** |
| [`GetGuid`](docs/valuestoreutils/Documentation/Get.md#getguid) | key [defaultValue = default] | returns the Guid, or `defaultValue`, **no message** | Reads a Guid, from a Guid or text. **Has limits.** |

### ValueStoreUtils: Try Get

**No message, except for `TryGetEnum`:** a missing key, a null value and a value that cannot be converted all give `false`. [Why](docs/valuestoreutils/README.md#normal-negative-vs-operational-failure).

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetString`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads a value as text. Another type is converted. **Has limits.** |
| [`TryGetInt32`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads a whole number. A stored fraction is rounded. **Has limits.** |
| [`TryGetInt64`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads a large whole number. A stored fraction is rounded. **Has limits.** |
| [`TryGetDouble`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads a number with a fraction. In text, a comma is accepted only between groups of three digits: `1,5` is refused and `1,234.56` works. `1,500` is 1500, and `1.234` is 1.234. **Has limits.** |
| [`TryGetDecimal`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads an exact decimal number. In text, a comma is accepted only between groups of three digits: `1,5` is refused and `1,234.56` works. `1,500` is 1500, and `1.234` is 1.234. **Has limits.** |
| [`TryGetBoolean`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads a Boolean. Accepts true/false, 1/0 and yes/no/y/n. **Has limits.** |
| [`TryGetDateTime`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads a date and time. The month comes first. **Has limits.** |
| [`TryGetGuid`](docs/valuestoreutils/Documentation/TryGet.md#trygetstring-trygetint32-trygetint64-trygetdouble-trygetdecimal-trygetboolean-trygetdatetime-trygetguid) | key | value, returns `true` when there was a value that could be converted, **no message** | Reads a Guid. **Has limits.** |
| [`TryGetEnum`](docs/valuestoreutils/Documentation/TryGet.md#trygetenum) | key, enumTypeName | found, value | Reads a member of an enum type, from its name or number. Refuses what the enum does not define. **Never take `enumTypeName` from data.** A missing key is `true`, with `found` = `false`. **Has limits.** |

### ValueStoreUtils: Helpers

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`IsEmpty`](docs/valuestoreutils/Documentation/Helpers.md#isempty) | key | isEmpty | Tells if a key is missing, is null, or has only blank text. **Has limits.** |
| [`AddIfMissing`](docs/valuestoreutils/Documentation/Helpers.md#addifmissing) | key, value | added | Sets a value only when the key is not there yet. Refuses NaN and Infinity. **Has limits.** |
| [`RemoveAndGetValue`](docs/valuestoreutils/Documentation/Helpers.md#removeandgetvalue) | key | found, value | Removes a key and gives its value. A missing key is `true`, with `found` = `false`. **Has limits.** |
| [`Merge`](docs/valuestoreutils/Documentation/Helpers.md#merge) | sourceJson, overwrite | mergedCount | Adds the top-level properties of a JSON object. A nested object is replaced as a whole. All or nothing. **Has limits.** |
| [`FindKeysJson`](docs/valuestoreutils/Documentation/Helpers.md#findkeysjson) | wildcardPattern | keysJson | Gives the keys that match a pattern with `*`, as a JSON array. Case follows `CaseSensitiveKeys`. |

### ValueStoreUtils: Path

A path is a text such as `Customer.Address.City`. The four `GetPath...` methods have **no message**: they give `defaultValue` when there is no usable value. [Why](docs/valuestoreutils/README.md#normal-negative-vs-operational-failure).

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetPathValue`](docs/valuestoreutils/Documentation/Path.md#trygetpathvalue) | path | found, value | Reads the value at a path as it is. An object is the stored one, not a copy. A missing part is `true`, with `found` = `false`. **Has limits.** |
| [`GetPathString`](docs/valuestoreutils/Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime) | path [defaultValue = null] | returns the text, or `defaultValue`, **no message** | Reads a text at a path. **Has limits.** |
| [`GetPathInt32`](docs/valuestoreutils/Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime) | path [defaultValue = 0] | returns the number, or `defaultValue`, **no message** | Reads a whole number at a path. A stored fraction is rounded. **Has limits.** |
| [`GetPathBoolean`](docs/valuestoreutils/Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime) | path [defaultValue = false] | returns `true` or `false`, or `defaultValue`, **no message** | Reads a Boolean at a path. Accepts the same words as `GetBoolean`. **Has limits.** |
| [`GetPathDateTime`](docs/valuestoreutils/Documentation/Path.md#getpathstring-getpathint32-getpathboolean-getpathdatetime) | path [defaultValue = default] | returns the date, or `defaultValue`, **no message** | Reads a date and time at a path. The month comes first. **Has limits.** |
| [`SetPath`](docs/valuestoreutils/Documentation/Path.md#setpath) | path, value | – | Sets the value at a path, and makes the levels that are missing. It does not replace a value on the way, except null. **Has limits.** |

### ValueStoreUtils: Json

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`TryGetJson`](docs/valuestoreutils/Documentation/Json.md#trygetjson) | – | json | Gives the whole store as JSON text. **Every value is in it as plain text, also passwords.** **Has limits.** |
| [`TryLoadFromJson`](docs/valuestoreutils/Documentation/Json.md#tryloadfromjson) | json, clearExisting | loadedCount | Loads the properties of a JSON object. All or nothing. **Has limits.** |
| [`TryLoadFromObject`](docs/valuestoreutils/Documentation/Json.md#tryloadfromobject) | source, clearExisting | loadedCount | Loads the public properties of a .NET object. It runs every getter, **and loads a `Password` too**. All or nothing. **Has limits.** |

## WindowUtils

Finds windows and the controls in them. Also moves, resizes, activates and closes windows, and waits for them.

**Namespace:** `WindowAutomation` | **Assembly:** `WindowAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/windowutils/README.md) · [Examples and limits](docs/windowutils/Documentation/README.md)

Many methods here have **no message**. **Outputs** says what you get when there is nothing, such as zero or an empty list.

**A title does not prove which program a window belongs to.** Before you type a password or other data, [check which program the window belongs to](docs/windowutils/Documentation/ActivationAndZOrder.md#check-which-program-the-window-belongs-to).

`hWnd` is the handle of a window. Use it directly after you found it: it is not valid any more when the window closes, and Windows uses the number again. Zero means that nothing was found. More in [Notes & Caveats](docs/windowutils/README.md#notes--caveats).

**Jump to:** [Enumeration & Lookup](#windowutils-enumeration--lookup) · [State & Geometry](#windowutils-state--geometry) · [Activation & Z-Order](#windowutils-activation--z-order) · [Child / Multi-Window Enumeration](#windowutils-child--multi-window-enumeration)

### WindowUtils: Enumeration & Lookup

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetTopLevelWindows`](docs/windowutils/Documentation/EnumerationAndLookup.md#gettoplevelwindows) | – | returns a list of handles, or an empty list, **no message** | Gets all top-level windows, also hidden ones. The list needs a collection proxy and a loop: `EnumerateWindowsJson` does not. **Has limits.** |
| [`FindWindowByTitle`](docs/windowutils/Documentation/EnumerationAndLookup.md#findwindowbytitle) | title [exactMatch = true] | returns the handle, or zero, **no message** | Finds the first window with this title, or with this text in its title. `TryFindWindowByRegex` has a `message`. **Has limits.** |
| [`FindWindowByClass`](docs/windowutils/Documentation/EnumerationAndLookup.md#findwindowbyclass) | className | returns the handle, or zero, **no message** | Finds the first window of this window class. Upper and lower case do not matter. `TryFindWindowByRegex` has a `message`. **Has limits.** |
| [`FindWindowsByProcessId`](docs/windowutils/Documentation/EnumerationAndLookup.md#findwindowsbyprocessid) | processId | returns a list of handles, or an empty list, **no message** | Finds all windows of a process. The list needs a collection proxy and a loop. **Has limits.** |
| [`FindFirstWindowByProcessId`](docs/windowutils/Documentation/EnumerationAndLookup.md#findfirstwindowbyprocessid) | processId | returns the handle, or zero, **no message** | Finds the first window of a process, for a process with one window. **Has limits.** |
| [`GetForegroundWindow`](docs/windowutils/Documentation/EnumerationAndLookup.md#getforegroundwindow) | – | returns the handle, or zero when no window is active, **no message** | Gets the window that is active now. |
| [`TryFindWindowByRegex`](docs/windowutils/Documentation/EnumerationAndLookup.md#tryfindwindowbyregex) | titlePattern, classNamePattern [ignoreCase = true] | hWnd | Finds the first window whose title or class name, or both, match a regular expression. **`message` can have text with `true`:** windows before this one were skipped. **`false` with an empty `message` means not found.** **Has limits.** |
| [`EnumerateWindowsJson`](docs/windowutils/Documentation/EnumerationAndLookup.md#enumeratewindowsjson) | [visibleOnly = true] [processId = 0] | json | Lists the windows as JSON, with handle, title, class, process, state and position. It needs no collection proxy. **Has limits.** |

### WindowUtils: State & Geometry

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetWindowBoundsAsRectangle`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowboundsasrectangle-getwindowbounds) | hWnd | bounds | Gets the position and size of a window as a `System.Drawing.Rectangle`. **Has limits.** |
| [`GetWindowBounds`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowboundsasrectangle-getwindowbounds) | hWnd | left, top, width, height | Gets the position and size of a window as four numbers. **Has limits.** |
| [`SetWindowBounds`](docs/windowutils/Documentation/StateAndGeometry.md#setwindowbounds-movewindow-resizewindow) | hWnd, left, top, width, height | – | Moves and resizes a window. Restore a minimized window first. **Has limits.** |
| [`MoveWindow`](docs/windowutils/Documentation/StateAndGeometry.md#setwindowbounds-movewindow-resizewindow) | hWnd, left, top | – | Moves a window. Its size stays the same. Restore a minimized window first. **Has limits.** |
| [`ResizeWindow`](docs/windowutils/Documentation/StateAndGeometry.md#setwindowbounds-movewindow-resizewindow) | hWnd, width, height | – | Changes the size of a window. Its position stays the same. Restore a minimized window first. **Has limits.** |
| [`GetWindowTitle`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowtitle-trygetwindowtitle) | hWnd | returns the title, or an empty text, **no message** | Gets the title of a window. Empty can also mean that the handle is not valid: `TryGetWindowTitle` tells you. **Has limits.** |
| [`TryGetWindowTitle`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowtitle-trygetwindowtitle) | hWnd | title | Gets the title of a window. `false` means that the handle is not valid. **Has limits.** |
| [`GetWindowClassName`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowclassname-trygetwindowclassname) | hWnd | returns the class name, or an empty text, **no message** | Gets the class name of a window. `TryGetWindowClassName` tells you if the handle is not valid. |
| [`TryGetWindowClassName`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowclassname-trygetwindowclassname) | hWnd | className | Gets the class name of a window. `false` means that the handle is not valid. |
| [`GetWindowProcessId`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowprocessid-trygetwindowprocessid) | hWnd | returns the process ID, or 0, **no message** | Gets the ID of the process that a window belongs to. `TryGetWindowProcessId` tells you if the handle is not valid. |
| [`TryGetWindowProcessId`](docs/windowutils/Documentation/StateAndGeometry.md#getwindowprocessid-trygetwindowprocessid) | hWnd | processId | Gets the ID of the process that a window belongs to. `false` means that the handle is not valid. |
| [`IsWindowVisible`](docs/windowutils/Documentation/StateAndGeometry.md#iswindowvisible) | hWnd | returns `true` or `false`, and `false` for a handle that is not valid, **no message** | Tells if a window is visible. **Has limits.** |
| [`IsWindowResponding`](docs/windowutils/Documentation/StateAndGeometry.md#iswindowresponding) | hWnd | returns `true` or `false`, and `false` for a zero handle or a closed window, **no message** | Tells if the program of a window answers. Check with `TryGetWindowState` before you say that it hangs. **Has limits.** |
| [`IsWindowEnabled`](docs/windowutils/Documentation/StateAndGeometry.md#iswindowenabled-trygetwindowenabled) | hWnd | returns `true` or `false`, and `false` for a handle that is not valid, **no message** | Tells if a window accepts input. `false` while a modal dialog blocks it. `TryGetWindowEnabled` tells you if the handle is not valid. **Has limits.** |
| [`TryGetWindowEnabled`](docs/windowutils/Documentation/StateAndGeometry.md#iswindowenabled-trygetwindowenabled) | hWnd | enabled | Tells if a window accepts input. `false` as the result means that the handle is not valid. **Has limits.** |
| [`TryGetWindowState`](docs/windowutils/Documentation/StateAndGeometry.md#trygetwindowstate-iswindowminimized-iswindowmaximized) | hWnd | state | Gets if a window is `Normal`, `Minimized` or `Maximized`. **Has limits.** |
| [`IsWindowMinimized`](docs/windowutils/Documentation/StateAndGeometry.md#trygetwindowstate-iswindowminimized-iswindowmaximized) | hWnd | returns `true` or `false`, and `false` for a handle that is not valid, **no message** | Tells if a window is minimized, also from a maximized state. `TryGetWindowState` tells you if the handle is not valid. **Has limits.** |
| [`IsWindowMaximized`](docs/windowutils/Documentation/StateAndGeometry.md#trygetwindowstate-iswindowminimized-iswindowmaximized) | hWnd | returns `true` or `false`, and `false` for a handle that is not valid, **no message** | Tells if a window is maximized and not minimized. `TryGetWindowState` tells you if the handle is not valid. **Has limits.** |
| [`SetWindowState`](docs/windowutils/Documentation/StateAndGeometry.md#setwindowstate) | hWnd, command | returns nothing, **no message** | Shows, hides, minimizes, maximizes or restores a window. **It does not tell you if that worked:** `TrySetWindowState` does. **Has limits.** |
| [`TrySetWindowState`](docs/windowutils/Documentation/StateAndGeometry.md#trysetwindowstate) | hWnd, command, timeoutMs | – | Shows, hides, minimizes, maximizes or restores a window, and waits until it has that state. `true` means that it is in that state, also when it already was. **Has limits.** |
| [`CloseWindow`](docs/windowutils/Documentation/StateAndGeometry.md#closewindow) | hWnd | – | Asks a window to close. **`true` means that the request was sent, not that the window closed:** wait with `WaitForWindowToClose`. **Has limits.** |

### WindowUtils: Activation & Z-Order

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`ActivateWindow`](docs/windowutils/Documentation/ActivationAndZOrder.md#activatewindow) | hWnd | – | Brings a window to the front and gives it the input focus. **`true` does not prove that it is in front:** check with `WaitForWindowActive` before you type. **Has limits.** |
| [`SetAlwaysOnTop`](docs/windowutils/Documentation/ActivationAndZOrder.md#setalwaysontop) | hWnd, alwaysOnTop | – | Keeps a window on top of all others, or ends that. **Has limits.** |
| [`WaitForWindowSimple`](docs/windowutils/Documentation/ActivationAndZOrder.md#waitforwindowsimple) | title, timeoutMs, pollIntervalMs | hWnd, returns `true` when found, and `false` when the time is over or `title` is empty, **no message** | Waits until a window with this text in its title appears. `WaitForWindow` tells the two reasons for `false` apart. **Has limits.** |
| [`WaitForWindow`](docs/windowutils/Documentation/ActivationAndZOrder.md#waitforwindow) | title, timeoutMs, pollIntervalMs | hWnd | Waits until a window with this text in its title appears. **`false` with an empty `message` means that the time is over.** **Has limits.** |
| [`WaitForWindowToClose`](docs/windowutils/Documentation/ActivationAndZOrder.md#waitforwindowtoclose) | hWnd, timeoutMs, pollIntervalMs | returns `true` when it is closed, and `false` when the time is over or for a zero handle, **no message** | Waits until a window is closed. **Has limits.** |
| [`WaitForWindowActive`](docs/windowutils/Documentation/ActivationAndZOrder.md#waitforwindowactive) | hWnd, timeoutMs, pollIntervalMs | returns `true` when it is active, and `false` when the time is over or for a zero handle, **no message** | Waits until a window is the active window. Use it after `ActivateWindow`. **Has limits.** |

### WindowUtils: Child / Multi-Window Enumeration

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`GetChildWindows`](docs/windowutils/Documentation/ChildWindows.md#getchildwindows) | hWndParent | returns a list of handles, or an empty list, **no message** | Gets all controls in a window, on all levels. **A zero `hWndParent` lists the windows of all programs.** The list needs a collection proxy and a loop. **Has limits.** |
| [`FindChildWindow`](docs/windowutils/Documentation/ChildWindows.md#findchildwindow) | hWndParent, title, className [exactMatch = true] | returns the handle, or zero, **no message** | Finds the first control with this title or class name, or both. Needs a valid parent. `TryFindChildWindowByRegex` has a `message`. **Has limits.** |
| [`TryFindChildWindowByRegex`](docs/windowutils/Documentation/ChildWindows.md#tryfindchildwindowbyregex) | hWndParent, titlePattern, classNamePattern [ignoreCase = true] | hWnd | Finds the first control whose text or class name, or both, match a regular expression. **`message` can have text with `true`:** controls before this one were skipped. **`false` with an empty `message` means not found.** **Has limits.** |

## WinEventUtils

Watches Windows UI events via the `SetWinEventHook` API and delivers them the moment they happen (no polling), exposing both a synchronous Wait model and a background Subscribe model over one engine.

**Namespace:** `WinEventAutomation` | **Assembly:** `WinEventAutomation`

[How to read this page](#how-to-read-this-page) · [Exact signatures](docs/wineventutils/README.md) · [Examples and limits](docs/wineventutils/Documentation/README.md)

`false` without a message can mean that nothing was found; the row says so.

**An event is a hint, not a proof.** Any program can raise an event for another program's window or copy a title, class, or process name; verify the live window (for example with `IsWindow` or `IsDialog`) before clicking or typing. Windows also drops events when the watch falls behind. More in [Notes & Caveats](docs/wineventutils/README.md#notes--caveats).

**Jump to:** [Lifecycle](#wineventutils-lifecycle) · [Filters](#wineventutils-filters) · [Wait methods](#wineventutils-wait-methods) · [Subscribe methods](#wineventutils-subscribe-methods) · [Tuning / ops](#wineventutils-tuning--ops)

### WinEventUtils: Lifecycle

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Initialize`](docs/wineventutils/Documentation/Lifecycle.md#initialize) | – | – | Starts the background hook thread (idempotent). Call before `Start`/`StartCategories`. **Has limits.** |
| [`Start`](docs/wineventutils/Documentation/Lifecycle.md#start-startcategories) | category | – | Activates one `WinEventCategory` and installs the WinEvent hook. Call `Stop` before changing categories. **Has limits.** |
| [`StartCategories`](docs/wineventutils/Documentation/Lifecycle.md#start-startcategories) | windows, foreground, dialogs, titles, states, menus, windowOps, session | – | Activates one or more categories via nullable Boolean checkboxes and installs the hook. Call `Stop` before changing categories. **Has limits.** |
| [`Stop`](docs/wineventutils/Documentation/Lifecycle.md#stop) | – | – | Unhooks and clears active categories; subscription queues stay so you can still drain them. **Has limits.** |

### WinEventUtils: Filters

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`BuildFilterJson`](docs/wineventutils/Documentation/Filters.md#buildfilterjson) | [process = null] [processesCsv = null] [className = null] [titleContains = null] [titleMatches = null] [hasButtonChildren = null] [excludeSelf = null]<br>**or** field, value [hasButtonChildren = null] | returns filter JSON, **no message** | Builds a compact filter JSON string from scalar parameters or one `WinEventFilterField`; omitted parameters are wildcards. **Has limits.** |

### WinEventUtils: Wait methods

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`WaitForWindowCreated`](docs/wineventutils/Documentation/WaitMethods.md#waitforwindowcreated) | filterJson, timeoutMs | eventData | Waits for a matching `WindowCreated` event (`Windows` category). **Has limits.** |
| [`WaitForWindowDestroyed`](docs/wineventutils/Documentation/WaitMethods.md#waitforwindowdestroyed) | filterJson, timeoutMs | eventData | Waits for a matching `WindowDestroyed` event (`Windows` category); carries the last known identity. **Has limits.** |
| [`WaitForWindowShown`](docs/wineventutils/Documentation/WaitMethods.md#waitforwindowshown) | filterJson, timeoutMs | eventData | Waits for a matching `WindowShown` event (`Windows` category). **Has limits.** |
| [`WaitForForegroundChanged`](docs/wineventutils/Documentation/WaitMethods.md#waitforforegroundchanged) | filterJson, timeoutMs | eventData | Waits for a matching `ForegroundChanged` event (`Foreground` category). **Has limits.** |
| [`WaitForTitleChanged`](docs/wineventutils/Documentation/WaitMethods.md#waitfortitlechanged) | filterJson, titleRegex, timeoutMs | eventData | Waits for a matching `TitleChanged` event (`Titles` category) whose new title matches `titleRegex`. **Has limits.** |
| [`WaitForDialogAppeared`](docs/wineventutils/Documentation/WaitMethods.md#waitfordialogappeared) | filterJson, timeoutMs | eventData | Waits for a matching dialog event (`Dialogs` category: `DialogAppeared`, `#32770` create/show, **and also returns when a dialog closes (`DialogClosed`)** — check `eventData.Category`). **Has limits.** |
| [`WaitForStateChanged`](docs/wineventutils/Documentation/WaitMethods.md#waitforstatechanged) | filterJson, stateRegex, timeoutMs | eventData | Waits for a matching `StateChanged` event (`States` category) whose normalized state matches `stateRegex`. **Has limits.** |
| [`WaitForMenuOpened`](docs/wineventutils/Documentation/WaitMethods.md#waitformenuopened) | filterJson, timeoutMs | eventData | Waits for a matching `MenuOpened` or `MenuPopupOpened` event (`Menus` category). **Has limits.** |
| [`IsWindow`](docs/wineventutils/Documentation/WaitMethods.md#iswindow-isdialog-ismenu) | filterJson | hwnd | Non-blocking check for a matching live top-level window. **`false` without a message means nothing was found.** **Has limits.** |
| [`IsDialog`](docs/wineventutils/Documentation/WaitMethods.md#iswindow-isdialog-ismenu) | filterJson | hwnd | Non-blocking check for a matching live `#32770` dialog window. **`false` without a message means nothing was found.** **Has limits.** |
| [`IsMenu`](docs/wineventutils/Documentation/WaitMethods.md#iswindow-isdialog-ismenu) | filterJson | hwnd | Non-blocking check for a matching live `#32768` menu window. **`false` without a message means nothing was found.** **Has limits.** |
| [`WasWindowCreated`](docs/wineventutils/Documentation/WaitMethods.md#waswindowcreated) | filterJson, withinLastMs | – | Non-blocking lookback for a matching `WindowCreated` event within `withinLastMs`. **`false` without a message means nothing was found**; `false` with a message means a failure or that the answer is not sure. **Has limits.** |
| [`CancelWaits`](docs/wineventutils/Documentation/WaitMethods.md#cancelwaits) | – | – | Releases all pending waits immediately; each returns `false` and reports a timeout. **Has limits.** |

### WinEventUtils: Subscribe methods

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`Subscribe`](docs/wineventutils/Documentation/Subscribe.md#subscribe-subscribecategories) | category, filterJson, subscriptionId | – | Registers a background subscription for one category; matching events are queued under `subscriptionId`. **Has limits.** |
| [`SubscribeCategories`](docs/wineventutils/Documentation/Subscribe.md#subscribe-subscribecategories) | windows, foreground, dialogs, titles, states, menus, windowOps, session, filterJson, subscriptionId | – | Registers a background subscription across one or more categories via nullable Boolean checkboxes. **Has limits.** |
| [`Unsubscribe`](docs/wineventutils/Documentation/Subscribe.md#unsubscribe) | subscriptionId | – | Removes a subscription and drops its queue; wakes a blocked `GetNextEvent` so it returns `false` with a message. **Has limits.** |
| [`GetNextEvent`](docs/wineventutils/Documentation/Subscribe.md#getnextevent) | subscriptionId, timeoutMs | eventData | Blocks up to `timeoutMs` for the next queued event. **`false` without a message means nothing was found (empty queue).** **Has limits.** |
| [`GetNextEvents`](docs/wineventutils/Documentation/Subscribe.md#getnextevents-getnexteventsjson) | subscriptionId, maxCount, drainMs | events | Takes up to `maxCount` events until `maxCount` is reached or `drainMs` is over (including after the first one); `drainMs` 0 does not wait. **Has limits.** |
| [`GetNextEventsJson`](docs/wineventutils/Documentation/Subscribe.md#getnextevents-getnexteventsjson) | subscriptionId, maxCount, drainMs | json | Same as `GetNextEvents`, returning the drained events as a JSON array. **Has limits.** |
| [`HasEvents`](docs/wineventutils/Documentation/Subscribe.md#hasevents) | subscriptionId | count | Reports the number of events currently queued for a subscription. |
| [`GetMissedEvents`](docs/wineventutils/Documentation/Subscribe.md#getmissedevents) | subscriptionId | droppedCount, patternTimeoutCount, eventsMayBeMissing | Reports queue drops, slow-pattern skips, and whether Windows may have dropped events or the watch is behind. **`true` can still set `message`** when Windows denied access to a process name. **Has limits.** |
| [`ClearQueue`](docs/wineventutils/Documentation/Subscribe.md#clearqueue) | subscriptionId | – | Drops all queued events for a subscription. **Has limits.** |

### WinEventUtils: Tuning / ops

| Method | Inputs | Outputs | What it does |
|---|---|---|---|
| [`SetDebounce`](docs/wineventutils/Documentation/Tuning.md#setdebounce) | eventName, debounceMs | – | Sets the per-`(hwnd, eventName)` debounce window (ms) using a string or `WinEventName`; also enables `ValueChanged`. **Has limits.** |
| [`SetQueueLimits`](docs/wineventutils/Documentation/Tuning.md#setqueuelimits) | maxEvents, overflowPolicy | – | Sets the per-subscription queue size limit and policy (`DropOldest`, `DropNewest`, or `Block`); a lower limit drops excess events immediately. **Has limits.** |
| [`DumpRecentEvents`](docs/wineventutils/Documentation/Tuning.md#dumprecentevents) | count | json | Returns the last `count` events (max 500) as a JSON array regardless of subscriptions; titles may contain customer names, remove them before logging. **Has limits.** |
