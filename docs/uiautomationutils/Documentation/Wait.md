# Wait

[Find a method](../../../CrossReference.md#uiautomationutils) · [Exact signatures](../README.md) · [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages) · [All pages](README.md)

Both `Simple`-suffixed methods return `bool` (found in time vs. not) with an
`out string message` and never throw. An argument error can stop the wait early with a message.
A timeout normally leaves `message` null. If Windows denies access to the target window after the last miss,
`message` says the other program possibly runs as administrator. The wait still uses the full time and returns
`false` with `timedOut` set to `true` on the methods that expose it. A desktop search gives no such warning.

When the program does not answer, a wait can take a little longer than `timeoutMs`:
each search gets at least 5 seconds. The result is then a normal timeout.

**On this page:** [WaitForElementByAutomationIdSimple](#waitforelementbyautomationidsimple) · [WaitForElementByAutomationId](#waitforelementbyautomationid) · [WaitForElementByNameSimple](#waitforelementbynamesimple) · [WaitForElementByName](#waitforelementbyname)

## WaitForElementByAutomationIdSimple

Waits for a descendant with the requested AutomationId.<br>
**In:** parent, automationId, timeoutMs, pollIntervalMs<br>
**Out:** element, `message`

**Example.**

```csharp
bool found = uia.WaitForElementByAutomationIdSimple(dialogWindow, "OkButton", timeoutMs: 5000, pollIntervalMs: 200, out AutomationElement okButton, out _);
if (found)
{
    uia.Invoke(okButton, out _);
}
```

```csharp
if (!uia.WaitForElementByAutomationIdSimple(dialogWindow, "OkButton", timeoutMs: 5000, pollIntervalMs: 200, out AutomationElement okButton, out string message))
{
    Logger.Warn(message ?? "OK button never appeared.");
}
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- Each search gets the remaining timeout, with a minimum of five seconds. A hung target can extend the wait. An argument error aborts early. A timeout normally leaves `message` null but may carry an access warning after the full wait. The forms with `timedOut` report `true` for either timeout and `false` for an argument error.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## WaitForElementByAutomationId

Waits for a descendant with the requested AutomationId.<br>
**In:** parent, automationId, timeoutMs, pollIntervalMs<br>
**Out:** element, timedOut, `message`

**Example.**

The `timedOut`-output overloads (`WaitForElementByAutomationId`,
`WaitForElementByName`) report which case caused a `false` return directly,
for designers that would rather branch on a Boolean than test `message` for
`null`:

```csharp
bool found = uia.WaitForElementByAutomationId(dialogWindow, "OkButton",
    timeoutMs: 5000, pollIntervalMs: 200,
    out AutomationElement okButton, out bool timedOut, out string message);

if (!found)
{
    if (timedOut)
        Logger.Warn("OK button never appeared within 5s.");
    else
        Logger.Error($"Wait aborted: {message}");
}
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- Each search gets the remaining timeout, with a minimum of five seconds. A hung target can extend the wait. An argument error aborts early. A timeout normally leaves `message` null but may carry an access warning after the full wait. The forms with `timedOut` report `true` for either timeout and `false` for an argument error.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## WaitForElementByNameSimple

Waits for a descendant with the requested name.<br>
**In:** parent, name, exactMatch, timeoutMs, pollIntervalMs<br>
**Out:** element, `message`

**Example.**

```csharp
bool appeared = uia.WaitForElementByNameSimple(statusPane, "Complete", exactMatch: false, timeoutMs: 30000, pollIntervalMs: 500, out AutomationElement _, out _);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- Each search gets the remaining timeout, with a minimum of five seconds. A hung target can extend the wait. An argument error aborts early. A timeout normally leaves `message` null but may carry an access warning after the full wait. The forms with `timedOut` report `true` for either timeout and `false` for an argument error.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)

## WaitForElementByName

Waits for a descendant with the requested name.<br>
**In:** parent, name, exactMatch, timeoutMs, pollIntervalMs<br>
**Out:** element, timedOut, `message`

**Example.**

```csharp
uia.WaitForElementByName(parent, "Save", true, 5000, 200, out AutomationElement element, out bool timedOut, out string message);
```

**Limits**

- The first match is used without a warning if several elements match. Search within a smaller parent or inspect the descendants summary before acting.
- Each search gets the remaining timeout, with a minimum of five seconds. A hung target can extend the wait. An argument error aborts early. A timeout normally leaves `message` null but may carry an access warning after the full wait. The forms with `timedOut` report `true` for either timeout and `false` for an argument error.
- A failed lookup or pattern read can warn that the target runs as administrator. Check both programs’ rights and the selector. A desktop search gives no such warning.
- [Safe use: other programs and web pages](../README.md#safe-use-other-programs-and-web-pages)
