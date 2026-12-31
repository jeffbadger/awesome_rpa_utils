# Subscribe methods

[Find a method](../../../CrossReference.md#wineventutils) · [Exact signatures](../README.md#subscribe-methods) · [All pages](README.md)

Start a background watcher; matching events land in a per-subscription queue that the robot polls instead of blocking on a single `WaitForX` call.

> [!WARNING]
> **An event is a hint, not a proof.** Any program on the desktop can report an event for a window of another program, also a `WindowDestroyed` for a window that is still open. It can also copy a title, a class, or the file name of a program. Before the robot clicks or types, look at the window again, for example with [`IsWindow`](WaitMethods.md#iswindow-isdialog-ismenu) or [`IsDialog`](WaitMethods.md#iswindow-isdialog-ismenu). See [Notes & Caveats](../README.md#notes--caveats).

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why (except `GetNextEvent`, where `false` with `message` `null` is a normal empty-queue timeout). Never throws.
- Call `Initialize` and `Start`/`StartCategories` with the categories your subscriptions need so events are captured and queued.

**On this page:** [Subscribe, SubscribeCategories](#subscribe-subscribecategories) · [Unsubscribe](#unsubscribe) · [GetNextEvent](#getnextevent) · [GetNextEvents, GetNextEventsJson](#getnextevents-getnexteventsjson) · [HasEvents](#hasevents) · [GetMissedEvents](#getmissedevents) · [ClearQueue](#clearqueue)

## Subscribe, SubscribeCategories

- `Subscribe`: Registers a subscription for a single `WinEventCategory` — the common case.
- `SubscribeCategories`: Registers a subscription across one or more categories using one nullable Boolean checkbox per category.

**In:**
- `Subscribe`: `category`, `filterJson`, `subscriptionId`
- `SubscribeCategories`: `windows`, `foreground`, `dialogs`, `titles`, `states`, `menus`, `windowOps`, `session`, `filterJson`, `subscriptionId`

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Register a single-category dialog guardian and a multi-category subscription with checkboxes.

```csharp
events.Subscribe(WinEventCategory.Dialogs, "{\"process\":\"myapp\"}", "guardian", out string message);

// More than one category, with one checkbox per category (same nullable
// shape as StartCategories):
events.SubscribeCategories(
    windows: true, foreground: null, dialogs: true,
    titles: null, states: null, menus: null, windowOps: null, session: null,
    "{\"process\":\"myapp\"}", "guardian2", out message);
```

**Limits**

- Call `Initialize` and `Start`/`StartCategories` with the matching categories for events to arrive.
- `subscriptionId` is case-insensitive, must not be empty, and must be unique (a duplicate id returns `false` with a message).
- `filterJson`: `null` or empty matches all events in the chosen categories; malformed filter JSON, an unknown key, a value of the wrong type, a `processes` list without names, or an uncompilable `titleMatches` regex returns `false` with a message.
- `SubscribeCategories`: Every flag is nullable — an unwired port is treated the same as an explicit `false`. Returns `false` if every flag is `false`/unset.
- Each subscription has a bounded queue (default 1,000 events, `DropOldest`; change with [`SetQueueLimits`](Tuning.md#setqueuelimits)) and its own debounce state ([`SetDebounce`](Tuning.md#setdebounce)). Check [`GetMissedEvents`](#getmissedevents) to detect queue drops, slow-pattern skips, unnamed processes, or Windows backlog losses.

## Unsubscribe

Removes a subscription and drops its queue.

**In:** `subscriptionId`

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Remove the `"guardian"` subscription when monitoring is no longer needed.

```csharp
events.Unsubscribe("guardian", out string message);
```

**Limits**

- Drops the subscription's queue immediately; any events not yet drained are discarded.
- Wakes a blocked [`GetNextEvent`](#getnextevent) on that subscription promptly — instead of waiting out its full timeout on a removed subscription, the blocked call returns `false` with a message.
- Returns `false` with a message if no subscription with `subscriptionId` exists.

## GetNextEvent

Blocks up to `timeoutMs` for the next queued event on a subscription and dequeues one `WinEventData` object.

**In:** `subscriptionId`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success or empty-queue timeout; set on failure)

**Example.** Poll a `"guardian"` subscription in a loop with a 5-second timeout.

```csharp
while (true)
{
    bool hasEvent = events.GetNextEvent("guardian", 5000, out WinEventData dialog, out string message);
    if (!hasEvent)
    {
        if (message != null) break; // real failure (e.g. unsubscribed)
        continue;                    // normal empty-queue timeout
    }

    // Verify the live window before acting on dialog...
}
```

**Limits**

- Always dequeues at most one event, returning `WinEventData` directly (no separate JSON+handle overload or `...AsEventData` sibling, and no separate `hasEvent` output).
- **`false` with a `null` `message` means the queue was still empty when `timeoutMs` elapsed** (a normal result). **`false` with `message` set** means a real operational failure, such as an unknown subscription or `Unsubscribe` removing the subscription while waiting (which wakes `GetNextEvent` promptly).
- A `timeoutMs` of 0 or negative does not wait (returns an event only if one is already queued; otherwise returns `false` with `message` `null` immediately).
- Does not report dropped events, slow-pattern timeouts, unnamed processes (an empty queue has no message), or Windows backlog losses — call [`GetMissedEvents`](#getmissedevents) to check whether events may have been missed.

## GetNextEvents, GetNextEventsJson

- `GetNextEvents`: Drains up to `maxCount` queued events into a `WinEventData[]` array, for at most `drainMs` milliseconds.
- `GetNextEventsJson`: Same as `GetNextEvents`, returning the drained events as a JSON array (the same shape `DumpRecentEvents` produces) for designers without a `WinEventData[]` proxy.

**In:** `subscriptionId`, `maxCount`, `drainMs`

**Out:**
- `GetNextEvents`: `events`, `message` (`null` on success, a reason on `false`)
- `GetNextEventsJson`: `json`, `message` (`null` on success, a reason on `false`)

**Example.** Drain up to 20 queued events over 250 ms as an array or as JSON, or take only already-queued events with `drainMs: 0`.

```csharp
if (events.GetNextEvents("guardian", 20, 250, out WinEventData[] batch, out string message))
{
    Console.WriteLine("Drained count: " + batch.Length);
}

// Non-blocking drain as JSON (for designers without a WinEventData[] proxy):
if (events.GetNextEventsJson("guardian", 20, 0, out string batchJson, out message))
{
    Console.WriteLine(batchJson);
}
```

**Limits**

- Takes events until `maxCount` is reached or `drainMs` milliseconds are over — it keeps waiting for more events even after the first one arrives, until `maxCount` or `drainMs` is reached.
- With `drainMs` 0 or negative, it takes only the events that are already in the queue (up to `maxCount`) and does not wait.
- When the subscription exists and no events arrive, returns `true` with an empty array (`"[]"` for `GetNextEventsJson`) and `message` `null`. Returns `false` with a message if the subscription does not exist.
- `GetNextEventsJson`: Produces the same JSON array shape as `DumpRecentEvents`, for designers without a `WinEventData[]` proxy.

## HasEvents

Reports the number of events currently queued for a subscription.

**In:** `subscriptionId`

**Out:** `count`, `message` (`null` on success, a reason on `false`)

**Example.** Check how many events are waiting in the `"guardian"` queue.

```csharp
if (events.HasEvents("guardian", out int queued, out string message))
{
    Console.WriteLine("Queued events: " + queued);
}
```

## GetMissedEvents

Reports how many events a subscription missed since it was created, and whether Windows may have dropped events or the watch is behind.

**In:** `subscriptionId`

**Out:** `droppedCount`, `patternTimeoutCount`, `eventsMayBeMissing`, `message` (`null` or unnamed-process notice on `true`; reason on `false`)

**Example.** Check whether the `"guardian"` subscription lost any events or fell behind.

```csharp
if (events.GetMissedEvents("guardian", out int dropped, out int patternTimeouts,
    out bool eventsMayBeMissing, out string message))
{
    if (dropped > 0 || patternTimeouts > 0 || eventsMayBeMissing || message != null)
    {
        // Re-check live windows (e.g. with IsWindow) and review filter/queue settings.
    }
}
```

**Limits**

- **Returns `true` when the subscription exists (even when nothing was missed), and `message` can still be set on `true`:** when set on `true`, `message` says how many events a filter on `process` or `processes` could not compare because Windows denied access to the program's name ([Programs without a name](Filters.md#programs-without-a-name)). `message` says nothing about `droppedCount`, `patternTimeoutCount`, or `eventsMayBeMissing`.
- `droppedCount` counts events lost because the queue was full or its limit was lowered: read the queue more often, use a narrower filter, or raise the limit with [`SetQueueLimits`](Tuning.md#setqueuelimits).
- `patternTimeoutCount` counts events whose title took longer than 250 ms for the subscription's `titleMatches` pattern: use a simpler pattern ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)).
- Both counts start at `Subscribe` and only go up (`ClearQueue` does not reset them), so compare against the value from your previous check.
- `eventsMayBeMissing` is about events that never reached the component. It is `true`:
  - When Windows may have dropped events since `Subscribe`, because at least 9,000 events waited (Windows keeps at most ~10,000 on Windows 11, or `Stop` was called while behind). Nobody knows how many, so the two counts do not change. It stays `true` for this subscription — unsubscribe and subscribe again to start fresh (a subscription created later starts with `false`).
  - While the watch is more than 1 second behind. This part goes away when the watch has caught up and nothing was lost.
- When `eventsMayBeMissing` is `true`, look at the live window itself, for example with [`IsWindow`](WaitMethods.md#iswindow-isdialog-ismenu). The usual cause is a slow filter, such as `hasButtonChildren` on windows with thousands of children, or a slow regex.

## ClearQueue

Drops all currently queued events for a subscription.

**In:** `subscriptionId`

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Discard stale queued events before starting a new transaction.

```csharp
events.ClearQueue("guardian", out string message);
```

**Limits**

- Drops only the events currently waiting in the queue; does not reset the counts (`droppedCount`, `patternTimeoutCount`) or `eventsMayBeMissing` reported by [`GetMissedEvents`](#getmissedevents).
