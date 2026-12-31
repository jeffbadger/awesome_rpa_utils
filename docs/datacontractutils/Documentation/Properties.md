# Properties

[Find a method](../../../CrossReference.md#datacontractutils) · [Exact types](../README.md#properties) · [All pages](README.md)

Choose where the definitions come from, and how strict the contract is.

> [!WARNING]
> **Setting a property too late stops the automation with an error.** A property cannot return `false`, so it throws. Only `MaximumInputCharacters` never throws.

**For every property on this page, except `MaximumInputCharacters`**

- Set it at design time, or in the automation before [`Initialize`](Initialization.md#initialize) or
  [`BeginInitialization`](Initialization.md#begininitialization).
- Setting it after initialization has started throws `InvalidOperationException`. After `Dispose` it throws
  `ObjectDisposedException`.
- You can set it while [`GetState`](Query.md#getstate) gives `NotInitialized`. That is also so after an `Initialize` that
  failed.
- Reading it never throws.

**On this page:** [InitializationSource, InitialItemsJson, InitialItemsFilePath](#initializationsource-initialitemsjson-initialitemsfilepath) · [SealAfterInitialization](#sealafterinitialization) · [CaseSensitiveNames](#casesensitivenames) · [MaximumItems](#maximumitems) · [MaximumInputCharacters](#maximuminputcharacters)

## InitializationSource, InitialItemsJson, InitialItemsFilePath

- `InitializationSource`: Where [`Initialize`](Initialization.md#initialize) finds the definitions: `None` (the default),
  `DesignTimeJson` or `JsonFile`.
- `InitialItemsJson`: The definitions as JSON text. Used with `DesignTimeJson`.
- `InitialItemsFilePath`: The path of a JSON file with the definitions. Used with `JsonFile`. The path is absolute, or
  relative to the folder of the program.

**Example.** The definitions are in the component. This is the text of `InitialItemsJson`:

```json
{"values":[
  {"name":"CustomerId","type":"String","defaultValue":null,"mustHaveValue":true},
  {"name":"Total","type":"Decimal","defaultValue":0},
  {"name":"Source","type":"String","defaultValue":"SAP","readOnly":true}
]}
```

Or they are in a file next to the program:

```csharp
bag.InitializationSource = DataContractInitializationSource.JsonFile;
bag.InitialItemsFilePath = @"Config\invoice-contract.json";
if (!bag.Initialize(out int loadedCount, out string message)) Log(message);
```

The JSON is an array, or an object `{ "values": [...] }`. Each entry must have `name` and `type`. It can also have
`defaultValue` (or `value`), `mustHaveValue`, `readOnly`, `writeOnce` and `sensitive`. The
[README](../README.md#design-time-initialization-template) has an example with every type, and
[`PopulateInitialItemsJsonTemplate`](Initialization.md#populateinitialitemsjsontemplate) writes a first row for you.

**Limits**

- **Setting one of them can throw:** after initialization has started, or after `Dispose`. Set them before `Initialize`.
- `InitializationSource`: a value that is not in the enum throws `ArgumentOutOfRangeException`.
- **Setting them loads nothing and checks nothing.** `Initialize` reads the JSON or the file, and returns `false` with a
  message when something is wrong. See [Mistakes in a definition](Initialization.md#mistakes-in-a-definition).
- `InitialItemsJson`, `InitialItemsFilePath`: a text or a file with more characters than
  [`MaximumInputCharacters`](#maximuminputcharacters) is refused before it is parsed, and reading a file stops at the
  limit. JSON can be nested 64 levels deep.
- `InitialItemsFilePath`: **A named pipe is not a file or a folder.** On Windows, a path can name a pipe of another
  program, such as `\\.\pipe\name` or `\\server\pipe\name`, and already the question if it exists can connect to that
  program. `Initialize` returns `false` when the path names one.
- `InitialItemsFilePath`: **A definition file on a network share:** when you call `Initialize`, Windows normally signs in
  to that server with the account of the robot, also when the file does not exist. The server gets the account name and a
  response from which a weak password can be guessed. Use only a path that you trust, and do not build it from outside
  data.
  - **Tested** on one Windows machine, with .NET 8 and .NET 10, a local account, and a stand-in for the server on the same
    machine that refused the sign-in.
  - **Not tested:** a server on another machine, a file that exists, an account of a company domain, saved passwords,
    WebDAV paths, mapped drives, and other Windows versions.

## SealAfterInitialization

Tells if `Initialize` makes the contract ready immediately. `true` when you do not set it.

**Example.** The automation loads the fixed items from the design-time JSON, and adds one item before it closes the contract.

```csharp
bag.SealAfterInitialization = false;
bag.Initialize(out int loadedCount, out string message);
bag.SetTypedValue("RunId", DataContractValueType.String, runId, out message);
bag.CompleteInitialization(out int itemCount, out message);      // now the contract is ready
```

**Limits**

- **Setting it can throw:** after initialization has started, or after `Dispose`. Set it before `Initialize`.
- With `false`, the initialization stays open after `Initialize`. The getters and setters return `false` until you call
  [`CompleteInitialization`](Initialization.md#completeinitialization).
- **Sealing is a guard against mistakes, not a lock.** [`BeginInitialization`](Initialization.md#begininitialization) works
  on a sealed contract, and can then replace items, also read-only ones.

## CaseSensitiveNames

Tells if `Total` and `total` are two different items. `false` when you do not set it: they are the same item.

**Example.** The names come from a system that uses `id` and `ID` for different fields.

```csharp
bag.CaseSensitiveNames = true;
bag.Initialize(out int loadedCount, out string message);
```

**Limits**

- **Setting it can throw:** after initialization has started, or after `Dispose`. Set it before `Initialize`.
- The names of the properties in a definition, such as `readOnly`, always need their exact case. This property changes only
  the names of items.

## MaximumItems

The largest number of items in the contract: 1 to 1,000,000, and 10,000 when you do not set it.

**Example.** A definition file must never have more than 200 fields. More than that is a mistake.

```csharp
bag.MaximumItems = 200;
if (!bag.Initialize(out int loadedCount, out string message)) Log(message);
```

**Limits**

- **Setting it can throw:** after initialization has started, or after `Dispose`. A number outside 1 to 1,000,000 throws
  `ArgumentOutOfRangeException`. Set it before `Initialize`, and check a number that comes from a settings file first.
- When a load would exceed the number, it returns `false` and changes nothing. The same is true for one new item in
  [`SetTypedValue`](Initialization.md#settypedvalue).

## MaximumInputCharacters

The longest text, in characters, that is parsed: 10,000,000 when you do not set it. `0` is the default, and a negative
number means no limit.

**Example.** The automation reads JSON from an outside system, and refuses everything above 100,000 characters.

```csharp
bag.MaximumInputCharacters = 100000;
if (!bag.SetFromJsonObject(json, DataContractUnknownNamePolicy.Ignore, out int updated, out int skipped, out string message))
    Log(message);
```

It can change at any time.

**Limits**

- It applies to definition JSON, the definition file, the JSON of `LoadJsonObject` and `SetFromJsonObject`, and the text of
  one value that is not a `String`, also in a table cell. A longer text is refused before it is parsed.
- `String` values and the number of table rows have no size limit: the automation has them in memory already.
  [`MaximumItems`](#maximumitems) limits the number of items.
- With a negative number, a very large file or text is read whole, and can use much memory.
