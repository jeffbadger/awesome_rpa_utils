# Properties

[Find a method](../../../CrossReference.md#uiautomationutils) · [Exact signatures](../README.md) · [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages) · [All pages](README.md)

**An element reference can go stale at any time** (the underlying UI
  closed, its control was removed, etc.) - property/action/take-lookup
  calls on a stale element throw `ElementNotAvailableException`, so all
  find/property/action methods catch it and report it via `message` (+ a
  `false` return) instead of throwing. Re-find the element (or check
  `IsElementAvailable` first) rather than caching a reference across a
  long-running automation step, the same caution `WindowUtils` already
  gives for raw window handles.

**On this page:** [GetName](#getname) · [GetAutomationId](#getautomationid) · [GetClassName](#getclassname) · [GetControlTypeName](#getcontroltypename) · [GetBoundingRectangleAsRectangle](#getboundingrectangleasrectangle) · [GetBoundingRectangle](#getboundingrectangle) · [IsEnabledSimple](#isenabledsimple) · [IsEnabled](#isenabled) · [IsOffscreenSimple](#isoffscreensimple) · [IsOffscreen](#isoffscreen) · [IsElementAvailable](#iselementavailable)

## GetName

Gets an element's Name property.<br>
**In:** element<br>
**Out:** name, `message`

**Example.**

```csharp
if (!uia.GetName(element, out string name, out string message))
{
    Logger.Warn($"Could not read Name: {message}");
}
```

**Limits**

- When Windows uses password text as the box name, the result hides it as an empty name, including a label equal to that text. Other labels remain visible. Reading `Current.Name` directly can expose the password.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetAutomationId

Gets an element's AutomationId property.<br>
**In:** element<br>
**Out:** automationId, `message`

**Example.**

```csharp
uia.GetAutomationId(element, out string automationId, out string message);
```

**Limits**

- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetClassName

Gets an element's window class name.<br>
**In:** element<br>
**Out:** className, `message`

**Example.**

```csharp
uia.GetClassName(element, out string className, out string message);
```

**Limits**

- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetControlTypeName

Reads a friendly control type such as `Button`.<br>
**In:** element<br>
**Out:** controlTypeName, `message`

**Example.**

```csharp
uia.GetName(element, out string name, out _);
uia.GetControlTypeName(element, out string type, out _);
if (type == "Button" && uia.IsEnabledSimple(element, out _))
{
    uia.Invoke(element, out _);
}
```

**Limits**

- If the provider reports no control type, the method returns `false` with a message.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetBoundingRectangleAsRectangle

Reads the element’s screen bounds as a rectangle.<br>
**In:** element<br>
**Out:** bounds, `message`

**Example.**

```csharp
uia.GetBoundingRectangleAsRectangle(element, out Rectangle bounds, out _);
mouse.MoveTo(bounds.X + bounds.Width / 2, bounds.Y + bounds.Height / 2, out _);
```

For designers without a `Rectangle` proxy, the scalar overload returns the
same bounds as `left`/`top`/`width`/`height`:

```csharp
uia.GetBoundingRectangle(element, out int left, out int top, out int width, out int height, out _);
mouse.MoveTo(left + width / 2, top + height / 2, out _);
```

**Limits**

- If the element has no screen rectangle, the method returns `false` with a message.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## GetBoundingRectangle

Reads screen bounds as four numbers for designers without a `Rectangle` proxy.<br>
**In:** element<br>
**Out:** left, top, width, height, `message`

**Example.**

```csharp
uia.GetBoundingRectangle(element, out int left, out int top, out int width, out int height, out string message);
```

**Limits**

- If the element has no screen rectangle, the method returns `false` with a message.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsEnabledSimple

Reports whether the element is enabled.<br>
**In:** element<br>
**Out:** returns the state. A non-null `message` indicates failure.

**Example.**

```csharp
bool state = uia.IsEnabledSimple(element, out string message);
```

**Limits**

- The result is the actual state. `message` contains text on failure.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsEnabled

Reports whether the element is enabled.<br>
**In:** element<br>
**Out:** returns the state, with `querySucceeded` and `message`. A failed query sets `querySucceeded` to `false`.

**Example.**

`IsEnabled`/`IsOffscreen` are the `querySucceeded`-output overloads of
`IsEnabledSimple`/`IsOffscreenSimple` that make the existing null-message
convention explicit as a Boolean:

```csharp
if (!uia.IsEnabled(element, out bool querySucceeded, out string message))
{
    if (!querySucceeded)
        Logger.Error($"Could not check whether the element is enabled: {message}");
    // else: querySucceeded is true and the element is genuinely disabled.
}
```

**Limits**

- The result is the actual state. `querySucceeded` is `false` on failure.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsOffscreenSimple

Reports whether the element is offscreen.<br>
**In:** element<br>
**Out:** returns the state. A non-null `message` indicates failure.

**Example.**

```csharp
bool state = uia.IsOffscreenSimple(element, out string message);
```

**Limits**

- The result is the actual state. `message` contains text on failure.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsOffscreen

Reports whether the element is offscreen.<br>
**In:** element<br>
**Out:** returns the state, with `querySucceeded` and `message`. A failed query sets `querySucceeded` to `false`.

**Example.**

```csharp
bool state = uia.IsOffscreen(element, out bool querySucceeded, out string message);
```

**Limits**

- The result is the actual state. `querySucceeded` is `false` on failure.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## IsElementAvailable

Returns True if the element is still available (its underlying UI hasn't gone away).<br>
**In:** element<br>
**Out:** returns availability, **no message**

**Example.**

```csharp
if (!uia.IsElementAvailable(cachedElement))
{
    // The underlying UI closed or changed - re-find it instead of using
    // the stale reference.
    uia.FindByAutomationId(parentWindow, "SomeControl", out cachedElement, out _);
}
```

**Limits**

- A null or stale reference returns `false` without a message.
- Searches and reads have a 30-second limit. If 16 calls are still waiting on other programs, a new search or read fails immediately.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)
