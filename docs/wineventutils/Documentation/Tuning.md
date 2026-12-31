# Tuning and operations

[Find a method](../../../CrossReference.md#wineventutils) · [Exact signatures](../README.md#tuning--ops) · [All pages](README.md)

Coalesce noisy events, bound subscription queue growth, and inspect recent activity for diagnostics.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why (`null` on success). Never throws.

**On this page:** [SetDebounce](#setdebounce) · [SetQueueLimits](#setqueuelimits) · [DumpRecentEvents](#dumprecentevents)

## SetDebounce

Sets the debounce window in milliseconds for an event name, dropping repeated `(hwnd, eventName)` events within the window.

**In:** `eventName` (`string` or `WinEventName`), `debounceMs`

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Tune `WindowShown` debounce and enable `ValueChanged` delivery with the enum overload.

```csharp
events.SetDebounce("WindowShown", 150, out string message);        // dedupe per (hwnd, event name)
events.SetDebounce(WinEventName.ValueChanged, 50, out message);    // enum overload, no typos
```

**Limits**

- Dedupes per `(hwnd, eventName)` independently for each subscription, and once for all waits together. An event that did not match a consumer's filter does not count as the first one.
- Defaults: 150 ms for `WindowShown` and `WindowHidden` (a Save dialog can fire 4–6 `SHOW` events in ~200 ms, and debounce coalesces them to one), 0 ms otherwise. Negative `debounceMs` is treated as 0.
- **`ValueChanged` is off by default.** Call `SetDebounce("ValueChanged", 0, out _)` (or `WinEventName.ValueChanged`) to enable it without debounce for all `States` subscriptions on this component. It stays on across `Stop` and cannot be turned off again. Each keystroke can raise an event. A positive debounce keeps the first change and can miss the last one — read the current value directly when you need the final value. The diagnostic ring buffer still records `ValueChanged` events even when delivery is off.
- `Stop()` clears recorded debounce timestamps, while configured debounce windows (and `ValueChanged` being enabled) remain.

## SetQueueLimits

Sets the per-subscription queue size limit and overflow policy for existing and future subscriptions.

**In:** `maxEvents`, `overflowPolicy` (`string` or `WinEventOverflowPolicy`)

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Set a 1,000-event queue limit with `DropOldest` using either the string or enum overload.

```csharp
events.SetQueueLimits(1000, "DropOldest", out string message);
events.SetQueueLimits(1000, WinEventOverflowPolicy.DropOldest, out message);
```

**Limits**

- `maxEvents` must be 1 or greater. Valid policies are `"DropOldest"` (default, 1,000 events), `"DropNewest"`, and `"Block"`. Applies to both existing and future subscriptions.
- **`"Block"` behaves exactly like `"DropNewest"`.** It is accepted for compatibility only — the WinEvent hook thread must never block, so when a queue is full, `DropOldest` discards the oldest queued event to make room while both `DropNewest` and `Block` discard the arriving event.
- A lower `maxEvents` limit immediately drops excess events from existing queues under the new policy (oldest for `DropOldest`, newest for `DropNewest` or `Block`). [`GetMissedEvents`](Subscribe.md#getmissedevents) counts every dropped event.
- **Memory:** each queued event can have a title of up to 1,000 characters, so a very high limit can use a lot of memory.

## DumpRecentEvents

Returns the last `count` events (newest last) from the engine's diagnostic ring buffer as a JSON array.

**In:** `count`

**Out:** `json`, `message` (`null` on success, a reason on `false`)

**Example.** Dump the last 50 events and strip window titles before logging.

```csharp
if (events.DumpRecentEvents(50, out string recent, out string message))
{
    var entries = System.Text.Json.Nodes.JsonNode.Parse(recent).AsArray();
    foreach (var entry in entries)
        entry.AsObject().Remove("Title");
    Console.WriteLine("Recent events: " + entries.ToJsonString());
}
```

**Limits**

- **Before logging `DumpRecentEvents`, remove window titles.** Even after `Stop`, the result includes window titles from all programs regardless of subscriptions. Titles may contain customer names or other sensitive data — remove them before logging.
- The engine keeps at most the last 500 events in a ring buffer regardless of subscriptions, so `DumpRecentEvents` works even when nothing was subscribed (returns `"[]"` if the engine was never initialized or `count <= 0`).
