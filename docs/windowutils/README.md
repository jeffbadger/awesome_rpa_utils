# WindowAutomation

A Pega Robot Studio-ready component (`WindowUtils`) that enumerates, locates,
moves/resizes, activates, and closes windows using the Win32 window APIs
(`EnumWindows`, `GetWindowRect`, `SetWindowPos`, and friends).

- Target frameworks: `net8.0-windows` and `net10.0-windows`
- Namespace: `WindowAutomation`
- Assembly: `WindowAutomation`

See the [Documentation](Documentation/README.md) folder for real-world usage
examples of every method.

Designed to be used alongside MouseUtils
(`MouseAutomation`), which already exposes a `GetWindowBounds`/`GetWindowAtPoint`
pair scoped to window-relative *clicking*: this component owns general window
management (finding, moving, activating, closing), independent of any input
component. A small amount of overlap (both components can get a window's
bounds) is intentional — each component is fully standalone with no shared
project reference.

To find a method by what it does, start at the [cross-reference](../../CrossReference.md#windowutils).

**Signatures:** [Enumeration & Lookup](#enumeration--lookup) · [State & Geometry](#state--geometry) · [Activation & Z-Order](#activation--z-order) · [Child / Multi-Window Enumeration](#child--multi-window-enumeration)

## Enums

### `ShowWindowCommand`
The window-state command applied by `TrySetWindowState` and `SetWindowState`, wrapping the Win32
`SW_*` constants: `Hide`, `Normal`, `Maximized`, `Minimized`, `Restore`.

### `WindowDisplayState`
A window's current display state, as reported by `TryGetWindowState` — the
read-side counterpart to `ShowWindowCommand`: `Normal`, `Minimized`, `Maximized`.
Visibility is a separate question (`IsWindowVisible`).

## Constructors

| Constructor | Description |
|---|---|
| `WindowUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `WindowUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Enumeration & Lookup

Examples and limits: [Enumeration & Lookup](Documentation/EnumerationAndLookup.md)

| Method | Signature | Description |
|---|---|---|
| `GetTopLevelWindows` | `List<IntPtr> GetTopLevelWindows()` | Gets all top-level windows via `EnumWindows`. Requires a Pega collection proxy and loop to consume — see its limits. |
| `FindWindowByTitle` | `IntPtr FindWindowByTitle(string title, bool exactMatch = true)` | Finds a top-level window by title (exact or substring match). Returns `IntPtr.Zero` if none matches. The first match wins; a title does not prove which program it is — see Notes & Caveats. |
| `FindWindowByClass` | `IntPtr FindWindowByClass(string className)` | Finds the first top-level window of the given window class. Returns `IntPtr.Zero` if none matches, or for a null/empty class. |
| `FindWindowsByProcessId` | `List<IntPtr> FindWindowsByProcessId(int processId)` | Finds all top-level windows owned by the given process ID. Requires a Pega collection proxy and loop — use `FindFirstWindowByProcessId` for the common single-window case. |
| `FindFirstWindowByProcessId` | `IntPtr FindFirstWindowByProcessId(int processId)` | Finds the first top-level window owned by the given process ID, for the common single-window case. Returns `IntPtr.Zero` if none matches. |
| `GetForegroundWindow` | `IntPtr GetForegroundWindow()` | Gets the handle of the current foreground (active) window. |
| `TryFindWindowByRegex` | `bool TryFindWindowByRegex(string titlePattern, string classNamePattern, out IntPtr hWnd, out string message, bool ignoreCase = true)` | Finds the first top-level window whose title and/or class name matches a regular expression. Returns True if found; `message` is `null` for a clean "no match", and set when the search couldn't run (no/invalid pattern), skipped a window or ran out of time. Never throws. |
| `EnumerateWindowsJson` | `bool EnumerateWindowsJson(out string json, out string message, bool visibleOnly = true, int processId = 0)` | Lists top-level windows as a JSON array of handle/title/class/process/visibility/enabled/state/bounds objects — a scalar alternative to `GetTopLevelWindows` that needs no collection proxy. Never throws. |

### State & Geometry

Examples and limits: [State & Geometry](Documentation/StateAndGeometry.md)

| Method | Signature | Description |
|---|---|---|
| `GetWindowBoundsAsRectangle` | `bool GetWindowBoundsAsRectangle(IntPtr hWnd, out Rectangle bounds, out string message)` | Gets the screen-space bounding rectangle of a window. Returns True on success; never throws. |
| `GetWindowBounds` | `bool GetWindowBounds(IntPtr hWnd, out int left, out int top, out int width, out int height, out string message)` | Same, as scalar left/top/width/height outputs for designers without a `Rectangle` proxy. |
| `SetWindowBounds` | `bool SetWindowBounds(IntPtr hWnd, int left, int top, int width, int height, out string message)` | Moves and/or resizes a window to the given rectangle. Waits at most about 5 seconds. Returns True on success; never throws. |
| `MoveWindow` | `bool MoveWindow(IntPtr hWnd, int left, int top, out string message)` | Moves a window without changing its size. Waits at most about 5 seconds. Returns True on success; never throws. |
| `ResizeWindow` | `bool ResizeWindow(IntPtr hWnd, int width, int height, out string message)` | Resizes a window without changing its position. Waits at most about 5 seconds. Returns True on success; never throws. |
| `GetWindowTitle` | `string GetWindowTitle(IntPtr hWnd)` | Gets a window's title text (empty string for both an invalid handle and a legitimately titleless window). |
| `TryGetWindowTitle` | `bool TryGetWindowTitle(IntPtr hWnd, out string title, out string message)` | Same, but returns False for an invalid/nonexistent handle instead of collapsing it to an empty string. |
| `GetWindowClassName` | `string GetWindowClassName(IntPtr hWnd)` | Gets a window's window-class name (empty string for an invalid handle too). |
| `TryGetWindowClassName` | `bool TryGetWindowClassName(IntPtr hWnd, out string className, out string message)` | Same, but returns False for an invalid/nonexistent handle instead of collapsing it to an empty string. |
| `GetWindowProcessId` | `int GetWindowProcessId(IntPtr hWnd)` | Gets the process ID that owns a window (0 for an invalid handle too). |
| `TryGetWindowProcessId` | `bool TryGetWindowProcessId(IntPtr hWnd, out int processId, out string message)` | Same, but returns False for an invalid/nonexistent handle instead of collapsing it to 0. |
| `IsWindowVisible` | `bool IsWindowVisible(IntPtr hWnd)` | Returns `true` if the window is visible. |
| `IsWindowResponding` | `bool IsWindowResponding(IntPtr hWnd)` | Returns `false` for a zero handle, a closed window or an unresponsive window. Check `TryGetWindowState` before treating it as hung. |
| `IsWindowEnabled` | `bool IsWindowEnabled(IntPtr hWnd)` | Returns `true` if the window accepts input; `false` while a modal dialog blocks it (or for an invalid handle). |
| `TryGetWindowEnabled` | `bool TryGetWindowEnabled(IntPtr hWnd, out bool enabled, out string message)` | Same, but returns False for an invalid/nonexistent handle instead of collapsing it to "disabled". |
| `TryGetWindowState` | `bool TryGetWindowState(IntPtr hWnd, out WindowDisplayState state, out string message)` | Gets whether a window is normal, minimized, or maximized. Returns True on success; never throws. |
| `IsWindowMinimized` | `bool IsWindowMinimized(IntPtr hWnd)` | Returns `true` if the window is minimized (including one minimized from a maximized state). |
| `IsWindowMaximized` | `bool IsWindowMaximized(IntPtr hWnd)` | Returns `true` if the window is maximized and not minimized. |
| `SetWindowState` | `void SetWindowState(IntPtr hWnd, ShowWindowCommand command)` | Applies a show/hide/minimize/maximize/restore state to a window. Waits at most about 5 seconds, and has no result. |
| `TrySetWindowState` | `bool TrySetWindowState(IntPtr hWnd, ShowWindowCommand command, int timeoutMs, out string message)` | Applies a show/hide/minimize/maximize/restore state, and waits at most `timeoutMs` until the window has it. Returns True if the window is in that state, and otherwise False with the reason; never throws. |
| `CloseWindow` | `bool CloseWindow(IntPtr hWnd, out string message)` | Asks a window to close by posting `WM_CLOSE`. Returns True if the request was posted, and False for a zero or invalid handle; never throws. |

### Activation & Z-Order

Examples and limits: [Activation & Z-Order](Documentation/ActivationAndZOrder.md)

| Method | Signature | Description |
|---|---|---|
| `ActivateWindow` | `bool ActivateWindow(IntPtr hWnd, out string message)` | Brings a window to the foreground and gives it input focus. Returns True on success; never throws. |
| `SetAlwaysOnTop` | `bool SetAlwaysOnTop(IntPtr hWnd, bool alwaysOnTop, out string message)` | Makes a window always-on-top (or removes that state). Waits at most about 5 seconds. Returns True on success; never throws. |
| `WaitForWindowSimple` | `bool WaitForWindowSimple(string title, int timeoutMs, int pollIntervalMs, out IntPtr hWnd)` | Polls for a window matching the title (substring, case-insensitive) until it appears or the timeout elapses. `hWnd == IntPtr.Zero` on `false` covers both timeout and an invalid title, indistinguishably. |
| `WaitForWindow` | `bool WaitForWindow(string title, int timeoutMs, int pollIntervalMs, out IntPtr hWnd, out string message)` | Same, plus a `message` output (`null` on a genuine timeout; set if `title` was null/empty and polling was refused), so the two `false` cases are distinguishable. |
| `WaitForWindowToClose` | `bool WaitForWindowToClose(IntPtr hWnd, int timeoutMs, int pollIntervalMs)` | Polls until a window handle is no longer valid, or the timeout elapses. Returns `false` immediately for zero, `-1` and `0xFFFF`. A closed window still gives `true`. |
| `WaitForWindowActive` | `bool WaitForWindowActive(IntPtr hWnd, int timeoutMs, int pollIntervalMs)` | Polls until the given window becomes the foreground window, or the timeout elapses. Returns `false` at once for a zero handle. |

### Child / Multi-Window Enumeration

Examples and limits: [Child Windows](Documentation/ChildWindows.md)

| Method | Signature | Description |
|---|---|---|
| `GetChildWindows` | `List<IntPtr> GetChildWindows(IntPtr hWndParent)` | Gets all descendant windows/controls of a parent window (recursively, not just immediate children). Requires a Pega collection proxy and loop — use `FindChildWindow` for the common single-match case. |
| `FindChildWindow` | `IntPtr FindChildWindow(IntPtr hWndParent, string title, string className, bool exactMatch = true)` | Finds a child window matching the given title and/or class name (exact and case-sensitive by default; `exactMatch: false` switches to case-insensitive substring). Returns `IntPtr.Zero` without a valid parent, or without a title and a class. |
| `TryFindChildWindowByRegex` | `bool TryFindChildWindowByRegex(IntPtr hWndParent, string titlePattern, string classNamePattern, out IntPtr hWnd, out string message, bool ignoreCase = true)` | Finds the first descendant whose text and/or class name matches a regular expression — the way to reach a WinForms control whose class name carries a per-run suffix. Same `message` contract as `TryFindWindowByRegex`; also rejects an invalid parent handle. Never throws. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **No method throws.** A method with an `out string message` returns `bool`. A failed Windows
  call (an invalid handle, a refused change) and bad arguments (a negative width, an empty
  title) both give `false`, with a human-readable reason in `message`. Only `WaitForWindow`,
  `TryFindWindowByRegex` and `TryFindChildWindowByRegex` can return `false` with an empty
  `message`: the time is over, or nothing was found.
- **20 of the 38 methods have no `message`.** Their rows in the
  [cross-reference](../../CrossReference.md#windowutils) say **no message**. An invalid handle or
  a failed Windows call gives the "nothing" result (zero, `false`, an empty text or an empty
  list), and `SetWindowState` has no result. Use the `Try*` method where one exists to tell these apart.
- **A title does not prove which program a window belongs to.** Any program can show a window
  with the title that you expect, and `FindWindowByTitle`, `WaitForWindow` and the regex
  searches return the first match without telling you about a second one. Before you type a
  password or other data, check the program with `TryGetWindowProcessId` — see
  [Activation & Z-Order](Documentation/ActivationAndZOrder.md#check-which-program-the-window-belongs-to).
- **A zero handle is never a success.** Zero is what a search returns when it found nothing.
  `CloseWindow`, `WaitForWindowToClose` and `WaitForWindowActive` return `false` for it, and
  `FindChildWindow` finds nothing. `CloseWindow` also refuses `0xFFFF` and `-1`, which Windows
  takes as "every window on the desktop". Only `GetChildWindows` accepts zero: it lists the
  top-level windows of all programs.
- **Administrator windows.** When Windows denies access (error 5), `CloseWindow`, `MoveWindow`,
  `ResizeWindow`, `SetWindowBounds` and `SetAlwaysOnTop` return `false` with the Windows reason
  and a hint that the other program may run as administrator. A normal robot's `SetWindowState`
  silently leaves such a window unchanged. `TrySetWindowState` returns `false` with the reason, after all of `timeoutMs`.
- **Window handles (`IntPtr`) are short-lived and become invalid once a window closes.**
  No method here holds a handle open, and none should be cached across a long-running
  automation step or between separate automation runs — re-find the window immediately
  before use instead (via `FindWindowByTitle`/`FindWindowByClass`/`FindFirstWindowByProcessId`/
  `WaitForWindow`/`WaitForWindowSimple`). The intended shape is producer → immediate consumer within one
  automation: a lookup/wait method produces a handle, and the very next steps (geometry,
  state, activation, wait, child-window methods) consume it, the same way a Pega flow
  wires one step's output port directly into the next step's input port. `WaitForWindowToClose`
  exists specifically to detect when a handle you're still holding has gone stale.
  **Windows uses the number of a closed window again** for a new window, possibly of another
  program. No method can see that an old handle now means another window.
- **Methods with their own limits.** Read them before you use the method:
  - Enumeration & Lookup: [`GetTopLevelWindows`](Documentation/EnumerationAndLookup.md#gettoplevelwindows), [`FindWindowByTitle`](Documentation/EnumerationAndLookup.md#findwindowbytitle), [`FindWindowByClass`](Documentation/EnumerationAndLookup.md#findwindowbyclass), [`FindWindowsByProcessId`](Documentation/EnumerationAndLookup.md#findwindowsbyprocessid), [`FindFirstWindowByProcessId`](Documentation/EnumerationAndLookup.md#findfirstwindowbyprocessid), [`TryFindWindowByRegex`](Documentation/EnumerationAndLookup.md#tryfindwindowbyregex), [`EnumerateWindowsJson`](Documentation/EnumerationAndLookup.md#enumeratewindowsjson)
  - State & Geometry: [`GetWindowBoundsAsRectangle`](Documentation/StateAndGeometry.md#getwindowboundsasrectangle-getwindowbounds), [`GetWindowBounds`](Documentation/StateAndGeometry.md#getwindowboundsasrectangle-getwindowbounds), [`SetWindowBounds`](Documentation/StateAndGeometry.md#setwindowbounds-movewindow-resizewindow), [`MoveWindow`](Documentation/StateAndGeometry.md#setwindowbounds-movewindow-resizewindow), [`ResizeWindow`](Documentation/StateAndGeometry.md#setwindowbounds-movewindow-resizewindow), [`GetWindowTitle`](Documentation/StateAndGeometry.md#getwindowtitle-trygetwindowtitle), [`TryGetWindowTitle`](Documentation/StateAndGeometry.md#getwindowtitle-trygetwindowtitle), [`IsWindowVisible`](Documentation/StateAndGeometry.md#iswindowvisible), [`IsWindowResponding`](Documentation/StateAndGeometry.md#iswindowresponding), [`IsWindowEnabled`](Documentation/StateAndGeometry.md#iswindowenabled-trygetwindowenabled), [`TryGetWindowEnabled`](Documentation/StateAndGeometry.md#iswindowenabled-trygetwindowenabled), [`TryGetWindowState`](Documentation/StateAndGeometry.md#trygetwindowstate-iswindowminimized-iswindowmaximized), [`IsWindowMinimized`](Documentation/StateAndGeometry.md#trygetwindowstate-iswindowminimized-iswindowmaximized), [`IsWindowMaximized`](Documentation/StateAndGeometry.md#trygetwindowstate-iswindowminimized-iswindowmaximized), [`SetWindowState`](Documentation/StateAndGeometry.md#setwindowstate), [`TrySetWindowState`](Documentation/StateAndGeometry.md#trysetwindowstate), [`CloseWindow`](Documentation/StateAndGeometry.md#closewindow)
  - Activation & Z-Order: [`ActivateWindow`](Documentation/ActivationAndZOrder.md#activatewindow), [`SetAlwaysOnTop`](Documentation/ActivationAndZOrder.md#setalwaysontop), [`WaitForWindowSimple`](Documentation/ActivationAndZOrder.md#waitforwindowsimple), [`WaitForWindow`](Documentation/ActivationAndZOrder.md#waitforwindow), [`WaitForWindowToClose`](Documentation/ActivationAndZOrder.md#waitforwindowtoclose), [`WaitForWindowActive`](Documentation/ActivationAndZOrder.md#waitforwindowactive)
  - Child / Multi-Window Enumeration: [`GetChildWindows`](Documentation/ChildWindows.md#getchildwindows), [`FindChildWindow`](Documentation/ChildWindows.md#findchildwindow), [`TryFindChildWindowByRegex`](Documentation/ChildWindows.md#tryfindchildwindowbyregex)
