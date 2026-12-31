# Lifecycle

[Find a method](../../../CrossReference.md#wineventutils) · [Exact signatures](../README.md#lifecycle) · [All pages](README.md)

Start the background hook thread, activate event categories, stop watching, and tear down the component.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why (`null` on success). Never throws.
- Call `Initialize()` then `Start(...)`/`StartCategories(...)` before any `WaitForX` or `Subscribe` call. If the engine is not running, a wait returns `false` immediately with a message.
- To change which categories are watched, call `Stop()` first — calling `Start`/`StartCategories` again while categories are already active fails rather than silently replacing them.

**On this page:** [Initialize](#initialize) · [Start, StartCategories](#start-startcategories) · [Stop](#stop) · [Dispose at the end](#dispose-at-the-end)

## Initialize

Starts the background hook thread (idempotent).

**In:** nothing

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Prepare the background hook thread at the start of an automation before choosing which categories to watch.

```csharp
var events = new WinEventUtils();
if (!events.Initialize(out string message))
{
    // Report message; SetWinEventHook requires Windows and a non-disposed instance.
}
```

**Limits**

- Requires Windows (`SetWinEventHook` is Windows-only).
- Once `Dispose()` has run, the instance is final — a later `Initialize()` returns `false` with a message; create a new `WinEventUtils` instance instead.
- Calling `Initialize()` more than once on a live instance is idempotent and returns `true`.

## Start, StartCategories

- `Start`: Activates a single `WinEventCategory` and installs the WinEvent hook — the common case for a simple wait.
- `StartCategories`: Activates one or more categories using one nullable Boolean checkbox per category, and installs the WinEvent hook.

**In:**
- `Start`: `category`
- `StartCategories`: `windows`, `foreground`, `dialogs`, `titles`, `states`, `menus`, `windowOps`, `session`

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Watch dialogs first, then stop and switch to watching windows, foreground changes, and dialogs together.

```csharp
var events = new WinEventUtils();
events.Initialize(out string message);

// A single category — the common case for a simple wait:
events.Start(WinEventCategory.Dialogs, out message);

// Later, to watch something different, Stop first:
events.Stop(out message);

// More than one category, with one checkbox per category. Every flag is
// nullable, so an unwired port (as on the Pega design surface, where every
// parameter always appears) reads the same as an explicit false:
events.StartCategories(
    windows: true, foreground: true, dialogs: true,
    titles: null, states: null, menus: null, windowOps: null, session: null,
    out message);
```

**Limits**

- Call `Initialize` then `Start`/`StartCategories` before any `WaitForX` or `Subscribe` call. Both call `Initialize` internally if it has not run yet, so calling `Initialize` first is optional but recommended for clearer error reporting.
- Fails rather than silently replacing what is being watched: calling either method again while categories are already active returns `false` with a message — call `Stop()` first.
- `StartCategories`: Every flag is nullable — an unwired port on the Pega design surface is treated the same as an explicit `false`. Returns `false` if every flag is `false`/unset (nothing to watch); `Start` always has one category, so it cannot hit that case.
- Waits until the hook is installed (at most 2 seconds), so an action right after it is seen. Returns `false` (with the Win32 error or timeout reason in `message`) when Windows refuses the hook or the hook thread does not answer in 2 seconds; call `Start`/`StartCategories` again to retry.
- Fails after `Dispose()` — the instance is final; create a new `WinEventUtils` instance instead.

## Stop

Unhooks the WinEvent hook and clears the active category set, while preserving subscription queues so they can still be drained.

**In:** nothing

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Stop watching before switching categories or draining any remaining events from a subscription queue.

```csharp
// Unhooks; queues are preserved and can still be drained.
events.Stop(out string message);
```

**Limits**

- Returns `false` with a message when the component was never initialized (nothing to stop).
- Clears recorded debounce timestamps (though `ValueChanged`, once enabled via `SetDebounce`, stays enabled across `Stop`).
- Calling `Stop` while the watch is more than 1 second behind counts as a loss: subscriptions do not get the events that still wait in Windows, `GetMissedEvents` reports `eventsMayBeMissing` as `true`, and `WasWindowCreated` reports that the answer is not sure for that time.

## Dispose at the end

`Dispose()` (inherited from `Component`) performs full teardown — it unhooks, stops the background hook thread, and clears all subscriptions, pending waiters, and debounce state. It is deterministic even if the robot re-initializes the component mid-run; a leaked hook would otherwise show up later as "events silently stopped".

```csharp
// Full teardown — unhooks, stops the thread, clears subscriptions/waiters.
events.Dispose();
```

`Dispose()` is safe to call multiple times. Once `Dispose()` runs, the instance is final — a later `Initialize()` or `Start()` returns `false`, so create a new `WinEventUtils` instance instead.
