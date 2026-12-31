# Worked examples

[Find a method](../../../CrossReference.md#wineventutils) · [Exact signatures](../README.md#methods) · [All pages](README.md)

Three end-to-end patterns combining `WinEventUtils` with other components: waiting for a dialog, running a background guardian, and dumping recent events in an exception handler.

**On this page:** [Wait for notepad, then click OK](#wait-for-notepad-then-click-ok) · [Guardian: watch for unexpected dialogs all run long](#guardian-watch-for-unexpected-dialogs-all-run-long) · [Black box: dump recent events in the exception handler](#black-box-dump-recent-events-in-the-exception-handler)

## Wait for notepad, then click OK

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.StartCategories(
    windows: true, foreground: null, dialogs: true,
    titles: null, states: null, menus: null, windowOps: null, session: null,
    out _);

// Launch notepad and wait for its window to appear.
System.Diagnostics.Process.Start("notepad.exe");
bool ok = events.WaitForWindowCreated("{\"process\":\"notepad\"}", 10000, out WinEventData created, out _);
if (!ok) { /* handle: message explains a timeout vs. a real error */ }

// Use the exact title and button for your application and language.
string filter = events.BuildFilterJson(process: "notepad", titleMatches: "^Page Setup$");
if (events.WaitForDialogAppeared(filter, 10000, out WinEventData dialog, out _) &&
    dialog.Category != "DialogClosed" &&
    events.IsDialog(filter, out IntPtr found, out _) && found == dialog.Hwnd)
{
    var dialogs = new DialogAutomation.DialogUtils();
    dialogs.ClickDialogButtonByText(found, "OK", out bool wasEnabled, out _);
}
```

## Guardian: watch for unexpected dialogs all run long

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Dialogs, out _);
events.Subscribe(WinEventCategory.Dialogs, "{\"process\":\"myapp\"}", "guardian", out _);

while (true)
{
    bool hasEvent = events.GetNextEvent("guardian", 5000, out WinEventData dialog, out _);
    if (!hasEvent) continue;

    if (dialog.Category == "DialogClosed") continue;
    var capture = new ScreenCaptureAutomation.ScreenCaptureUtils();
    if (capture.CaptureWindow(dialog.Hwnd, out var image, out _))
    {
        using (image) { /* inspect the image here */ }
    }

    if (dialog.Title != "Import complete") continue;
    string filter = events.BuildFilterJson(process: "myapp", titleMatches: "^Import complete$");
    if (events.IsDialog(filter, out IntPtr found, out _) && found == dialog.Hwnd)
    {
        var dialogs = new DialogAutomation.DialogUtils();
        dialogs.ClickDialogButtonByText(found, "OK", out bool wasEnabled, out _);
    }
}
```

Both examples check again just before clicking. This narrows the time for a window to change. It cannot prove identity. Another program can copy a title, class, and file name. `IsDialog` returns the first match, so both examples skip the click if the handle differs. Protect screenshots too, since the window may have changed before capture.

## Black box: dump recent events in the exception handler

```csharp
try
{
    // ... robot steps ...
}
catch (Exception ex)
{
    Log.Write("Automation failed with " + ex.GetType().Name);
    if (events.DumpRecentEvents(50, out string recent, out _))
    {
        var entries = System.Text.Json.Nodes.JsonNode.Parse(recent).AsArray();
        foreach (var entry in entries)
            entry.AsObject().Remove("Title");
        Log.Write("Recent events " + entries.ToJsonString());
    }
    throw;
}
```

The engine keeps the last 500 events in a ring buffer regardless of subscriptions, so `DumpRecentEvents` works even when nothing was subscribed. `WasWindowCreated` has its own list: the last 500 created windows of each process, and 5,000 in all, with at most 4 different titles for one window. So another program with many events does not hide a window.
