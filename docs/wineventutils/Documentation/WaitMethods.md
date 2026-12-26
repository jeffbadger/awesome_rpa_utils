# WaitMethods

Block until a matching event or timeout:

```csharp
bool ok = events.WaitForWindowCreated("{\"process\":\"notepad\"}", 10000,
    out WinEventData created, out string message);
if (ok)
    window.ActivateWindow(created.Hwnd, out _); // ready to pass to WindowUtils directly

// Non-blocking lookback instead of waiting:
bool wasCreated = events.WasWindowCreated("{\"process\":\"notepad\"}", 5000, out message);

// Non-blocking existence checks before waiting:
bool exists = events.IsWindow("{\"process\":\"notepad\"}", out IntPtr hwnd, out message);
bool dialogExists = events.IsDialog("{\"class\":\"#32770\"}", out IntPtr dialogHwnd, out message);
bool menuExists = events.IsMenu(null, out IntPtr menuHwnd, out message);
```

A wait always resolves to exactly one event — the first match, then it stops
listening — so every `WaitForX` method returns a single `WinEventData` object
directly; there's no separate JSON+handle overload or `...AsEventData`
sibling to pick between.

A wait returns `False` on any failure — a timeout, a stopped engine, a
malformed filter, or an uncompilable regex — with `message` explaining which;
there is no separate `timedOut` output. A timeout's message reads `"Timed out
after <n> ms waiting for <event>."`, so an automation that needs to branch on
timeout specifically (rather than treat every failure the same way) can check
for that prefix. A `timeoutMs` of 0 or negative is also an immediate timeout.
**Do not use `WaitForX` for file or process waits** — these are UI-event
waits; use `commandlineutils`/`serviceutils` for those. `CancelWaits`
releases every pending wait (each reports a timeout).

`WaitForWindowDestroyed` returns the `ClassName`, `Title`, `ProcessId` and
`ProcessName` that the component saw last, because the window is often gone when
Windows reports its end. A filter on them works for every top-level window that
was open at `Start`, and for every window that was still open when the component
handled an event of it. For any other window they can be empty, and the filter
does not match: a control inside a window that was open before `Start`, or a
window that opened and closed again within a moment. The end of an object inside a window, such as an
item of a list, does not count.

`WasWindowCreated` folds its answer into the return value the same way:
`True` means a matching event was found; `False` means either "not found"
(normal — `message` is null) or an operational failure (`message` is set).
There is no separate `out bool wasCreated`.
