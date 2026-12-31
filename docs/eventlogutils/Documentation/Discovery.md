# Discovery

[Find a method](../../../CrossReference.md#eventlogutils-discovery) · [Exact signatures](../README.md#discovery) · [All pages](README.md)

See which logs and sources this computer has, and register a source for the entries of your own automation.

**For every method on this page**

- The methods never throw, and look only at this computer.
- Except for `ListLogNames` and `ListLogNamesDelimited`, the result is `true` or `false`, and `message` says why it is `false`.
- **`false` from a `Does...` method can be a real "no" or a check that failed**, and `message` has text for both. Only
  `querySucceeded` tells them apart.

**On this page:** [ListLogNames, ListLogNamesDelimited](#listlognames-listlognamesdelimited) · [TryListLogNames](#trylistlognames) · [DoesLogExistSimple, DoesLogExist](#doeslogexistsimple-doeslogexist) · [DoesSourceExistSimple, DoesSourceExist](#doessourceexistsimple-doessourceexist) · [TryGetLogNameForSource](#trygetlognameforsource) · [CreateEventSource, CreateEventSourceSimple](#createeventsource-createeventsourcesimple) · [A source that is not found](#a-source-that-is-not-found)

## ListLogNames, ListLogNamesDelimited

- `ListLogNames`: Gives the names of all event logs of this computer, as a list.
- `ListLogNamesDelimited`: Gives the same names as one text, for designers without a `List<string>` proxy.

**In:** delimiter (only `ListLogNamesDelimited`), a comma when you leave it out

**Out:** returns the names. There is no `message`.

**Example.** The automation writes the names of all logs to its own log.

```csharp
List<string> logs = evtLog.ListLogNames();
string logsCsv = evtLog.ListLogNamesDelimited(); // for designers without a List<string> proxy

if (logs.Count == 0)
    Logger.Error("The names could not be read.");
else
    Logger.Info(logsCsv);
```

**Limits**

- **An empty result always means a failure**, and there is no `message` that says why. [`TryListLogNames`](#trylistlognames) says why.
- `ListLogNamesDelimited`: An empty `delimiter` puts nothing between the names. `TryListLogNames` uses a comma then.

## TryListLogNames

Gives the names of all event logs of this computer as one text, or says why it could not.

**In:** delimiter. When it is empty, a comma is used.

**Out:** logNames

**Example.** The automation reads the names, and logs the reason when that fails.

```csharp
if (!evtLog.TryListLogNames(",", out string names, out string listMessage))
    Logger.Error(listMessage);
```

## DoesLogExistSimple, DoesLogExist

- `DoesLogExistSimple`: Tells if this computer has a log with this name.
- `DoesLogExist`: Does the same, and `querySucceeded` says if the check worked.

**In:** logName. Upper and lower case are the same.

**Out:** querySucceeded (only `DoesLogExist`)

| Result | `querySucceeded` | `message` | Meaning |
|---|---|---|---|
| `true` | `true` | *(empty)* | The log exists. |
| `false` | `true` | *text* | A real "no": the search ran, and the name is not there. |
| `false` | `false` | *text* | The search did not run: the name was empty, or there was an error. The answer is not known. |

**Example.** The automation checks a log before it reads it.

```csharp
if (!evtLog.DoesLogExistSimple("Application", out string msg))
{
    // msg explains why - doesn't exist, or the check itself failed.
}
```

With `querySucceeded`, it can tell the two cases apart:

```csharp
if (!evtLog.DoesLogExist("Application", out bool querySucceeded, out string msg))
{
    if (!querySucceeded)
        Logger.Error($"Could not check whether the Application log exists: {msg}");
    else
        Logger.Warn(msg); // the log really does not exist, and msg says so
}
```

**Limits**

- `DoesLogExistSimple`: **`false` has a `message` also when the check worked**, so you cannot tell "it is not there" from "could not
  check". Use `DoesLogExist` when you must know.
- `DoesLogExist`: **After `false`, only `querySucceeded` tells "it is not there" from "could not check".** `message` has text in both
  cases.

## DoesSourceExistSimple, DoesSourceExist

- `DoesSourceExistSimple`: Tells if an event source with this name is registered on this computer.
- `DoesSourceExist`: Does the same, and `querySucceeded` says if the check worked.

**In:** sourceName

**Out:** querySucceeded (only `DoesSourceExist`)

| Result | `querySucceeded` | `message` | Meaning |
|---|---|---|---|
| `true` | `true` | *(empty)* | The source is registered. |
| `false` | `true` | *text* | A real "no": the search ran, and the source is not registered. |
| `false` | `false` | *text* | The answer is not known: the name was empty, there was an error, or Windows could not search each log (see [A source that is not found](#a-source-that-is-not-found)). |

**Example.** The automation checks its source before it writes the first entry.

```csharp
if (!evtLog.DoesSourceExistSimple("MyRpaBot", out string msg))
    Logger.Warn($"No entries will be written: {msg}");
```

With `querySucceeded`, it can tell a missing source from an answer that is not known:

```csharp
if (!evtLog.DoesSourceExist("MyRpaBot", out bool querySucceeded, out string msg))
{
    if (querySucceeded)
        Logger.Warn("MyRpaBot is not registered. Ask an administrator to register it.");
    else
        Logger.Warn($"It is not known if MyRpaBot is registered: {msg}");
}
```

**Limits**

- `DoesSourceExistSimple`: **`false` has a `message` also when the check worked**, so you cannot tell "it is not there" from "could not
  check". Use `DoesSourceExist` when you must know.
- `DoesSourceExist`: **After `false`, only `querySucceeded` tells "it is not there" from "could not check".** `message` has text in both
  cases.
- **Without administrator rights, a missing source gives no sure answer.** `message` then says that the source may be missing, and
  `querySucceeded` of `DoesSourceExist` is `false`. See [A source that is not found](#a-source-that-is-not-found).

## TryGetLogNameForSource

Finds the log that a registered source writes to.

**In:** sourceName

**Out:** logName

**Example.** The automation looks before it calls `CreateEventSource`, because a source can only be registered to one log.

```csharp
if (evtLog.TryGetLogNameForSource("MyRpaBot", out string logName, out string msg))
{
    Console.WriteLine($"MyRpaBot already writes to '{logName}'.");
}
```

**Limits**

- `false` means that the source is not registered, or that the answer is not known. `message` says which.
- **Without administrator rights, a missing source gives no sure answer:** `message` then says that it may be missing. See
  [A source that is not found](#a-source-that-is-not-found).

## CreateEventSource, CreateEventSourceSimple

- `CreateEventSource`: Registers a new event source, and creates the log when it does not exist. `alreadyExisted` says if the source was
  there already.
- `CreateEventSourceSimple`: Does the same, without `alreadyExisted`.

**In:** sourceName, logName

**Out:** alreadyExisted (only `CreateEventSource`). It is `true` when the source was already registered to this log. Then nothing changed,
and the result is `true`.

**Example.** The automation registers a source for its own entries, and then writes the first one. It can do this at each start: a source
that is already registered to the same log is not changed.

```csharp
// To register a new source, the automation must run as administrator.
if (evtLog.CreateEventSourceSimple("MyRpaBot", "Application", out string createMsg))
    evtLog.WriteEntrySimple("MyRpaBot", "Bot started successfully.", out _);
else
    Logger.Error(createMsg);
```

With `alreadyExisted`, it can log that the computer was changed:

```csharp
if (!evtLog.CreateEventSource("MyRpaBot", "Application", out bool alreadyExisted, out string createMsg))
    Logger.Error(createMsg);
else if (!alreadyExisted)
    Logger.Info("The source MyRpaBot is new on this computer.");
```

**Limits**

- **Needs administrator rights** to register a source. It is needed one time, and it is a change in the registry for the whole computer.
  Without the rights, the result is `false`, and `message` says so.
- **A source stays with its log.** Windows only allows a source to be registered to one log for its lifetime. A call with another
  `logName` for an existing source returns `false`, and a retry does not help. The only fix is to delete the source and create it
  again outside this component: it has no `DeleteEventSource`, on purpose.
- **Similar log names:** a new log can have a name that starts with the same 8 characters as another log. Tested on Windows build 26300:
  each log then has only its own entries.
- **The message file** of a new source is `EventLogMessages.dll` of the .NET Framework, in the Windows folder. A user without
  administrator rights cannot change it. If a source has a message file that is gone, its entries have no description, and
  `messageContains` does not find them.

## A source that is not found

Without administrator rights Windows may not search each log, such as Security. A source that is not found then gives `false`, and
`message` says that it may be missing, or be in a log such as Security. `querySucceeded` of `DoesSourceExist` is `false`, because the
answer is not known.

This is so for `DoesSourceExist`, `DoesSourceExistSimple` and `TryGetLogNameForSource`, and for `WriteEntry` and `WriteEntrySimple`, which
say it in `errorMessage`. A source that is found gives `true`, also without administrator rights.
