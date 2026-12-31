# DataContractAutomation

A Pega Robot Studio-ready component (`DataContractUtils`) for storing named, typed
values without creating a custom class or collection proxy. Initialization
defines the data contract; after sealing, runtime setters can update existing
items but cannot accidentally create misspelled names or change types. Like
every component in this suite, its methods report recoverable failures as
`False` with a descriptive message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `DataContractAutomation`
- Assembly: `DataContractAutomation`

See the [Documentation](Documentation/README.md) folder for initialization,
transaction-processing, bulk-update, and reset examples.

## DataContractUtils vs. ValueStoreUtils

Both hold named values in memory for a running automation and share the same
never-throws contract, which makes them easy to reach for interchangeably —
but they make opposite tradeoffs, and picking the wrong one costs you either
safety or flexibility.

| | `DataContractUtils` | `ValueStoreUtils` |
|---|---|---|
| **Model** | Schema-first: define a typed contract, seal it, then populate | Schema-free: any key settable/retypeable at any time |
| **Use it for** | A phased workflow with a known, fixed set of fields — a "form" the automation fills in and validates before handoff | Passing loosely-typed data between steps — screen-scrape results, business-object fields, config values, work-item data |
| **Type safety** | A closed declared type per item; a wrong-type write or a misspelled name fails instead of silently creating/retyping something | `object`-typed values with forgiving converters (`GetInt32`, `GetBoolean` accepting `1/0`/`yes`/`no`, etc.) that coerce from whatever's actually stored |
| **Structure** | Flat — one name, one scalar or JSON-blob value | Supports nested structures via dot-notation path access (`GetPathString("Customer.Address.City")`, `SetPath`) |
| **Per-field policy** | `mustHaveValue`, `readOnly`, `writeOnce`, `sensitive` (redacted from snapshots) enforced per item | None — no policy layer |
| **Missing-value handling** | A present item of the wrong type is a real `False`/message failure | A missing key, null value, or failed conversion are all "normal negative" outcomes that fall back to a default, not an operational failure |

**Use `DataContractUtils`** when you want a validated contract: known fields,
enforced types, and required/read-only/write-once/sensitive rules that catch
a misspelled name or wrong type at the point of use rather than downstream.

**Use [`ValueStoreUtils`](../valuestoreutils/README.md)** when the shape of the data isn't fixed up front, or
when values naturally arrive as strings/loosely-typed and you want forgiving
conversion plus dot-notation access into nested structures, without an
initialization/seal step in the way.

## Types

### `DataContractValueType`

Supported declared types: `String`, `Boolean`, `Int32`, `Int64`, `Decimal`,
`Double`, `DateTime`, `Json`, and `Null`.

### Lifecycle and policy enums

| Enum | Values | Purpose |
|---|---|---|
| `DataContractState` | `NotInitialized`, `Initializing`, `Ready`, `Disposed` | Reports the component lifecycle phase. |
| `DataContractInitializationSource` | `None`, `DesignTimeJson`, `JsonFile` | Selects how `Initialize` preloads definitions. |
| `DataContractConflictPolicy` | `Fail`, `Replace`, `KeepExisting` | Controls duplicate names during initialization loads. |
| `DataContractUnknownNamePolicy` | `Fail`, `Ignore` | Controls unknown names during runtime bulk updates. |

## Constructors

| Constructor | Description |
|---|---|
| `DataContractUtils()` | Creates an empty, uninitialized component. |
| `DataContractUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Properties

Examples and limits: [Properties](Documentation/Properties.md)

| Property | Type | Description |
|---|---|---|
| `MaximumItems` | `int` | Maximum definitions, from 1 through 1,000,000. Default 10,000. **Can throw:** setting it after initialization has started or after `Dispose`, or to a number outside the range, stops the automation. Set it before `Initialize`. |
| `CaseSensitiveNames` | `bool` | Selects ordinal or ordinal-ignore-case names before initialization. Default `False`. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. |
| `InitialItemsJson` | `string` | Embedded typed definitions used by `Initialize`. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. |
| `InitialItemsFilePath` | `string` | Absolute or application-base-relative typed JSON definition file. Use only a path that you trust. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. |
| `InitializationSource` | `DataContractInitializationSource` | Selects empty, embedded-JSON, or JSON-file initialization. **Can throw:** setting it after initialization has started or after `Dispose`, or to a value that is not in the enum, stops the automation. Set it before `Initialize`. |
| `MaximumInputCharacters` | `int` | The longest text, in characters, that is parsed. Default 10,000,000. `0` = the default, a negative number = no limit. See [Limits](#limits). |
| `SealAfterInitialization` | `bool` | Makes `Initialize` enter `Ready` immediately. Default `True`. **Can throw:** setting it after initialization has started or after `Dispose` stops the automation. Set it before `Initialize`. |

## Design-time initialization template

For a known set of values, set `InitializationSource` to `DesignTimeJson`,
paste the following template into `InitialItemsJson`, and call `Initialize`
once during project startup. The template is valid JSON and demonstrates every
supported definition option:

```json
{
  "values": [
    {
      "name": "CustomerId",
      "type": "String",
      "defaultValue": null,
      "mustHaveValue": true
    },
    {
      "name": "InvoiceTotal",
      "type": "Decimal",
      "defaultValue": 0,
      "mustHaveValue": true
    },
    {
      "name": "RequiresReview",
      "type": "Boolean",
      "defaultValue": false
    },
    {
      "name": "AttemptNumber",
      "type": "Int32",
      "defaultValue": 0
    },
    {
      "name": "ExternalReference",
      "type": "Int64",
      "defaultValue": null
    },
    {
      "name": "ConfidenceScore",
      "type": "Double",
      "defaultValue": 0.0
    },
    {
      "name": "ReceivedUtc",
      "type": "DateTime",
      "defaultValue": null
    },
    {
      "name": "SourceSystem",
      "type": "String",
      "defaultValue": "SAP",
      "readOnly": true
    },
    {
      "name": "ConfirmationNumber",
      "type": "String",
      "defaultValue": null,
      "writeOnce": true
    },
    {
      "name": "AccountNumber",
      "type": "String",
      "defaultValue": null,
      "sensitive": true
    },
    {
      "name": "InvoicePayload",
      "type": "Json",
      "defaultValue": {
        "lines": [],
        "currency": "USD"
      }
    },
    {
      "name": "OptionalComment",
      "type": "Null",
      "defaultValue": null
    }
  ]
}
```

Each entry requires `name` and `type`. `defaultValue` is restored by
`ResetValues`; `mustHaveValue` is checked by `ValidateRequiredValuesPresent`; `readOnly`
prevents runtime changes; `writeOnce` permits one assignment until reset; and
`sensitive` redacts the value from `GetSnapshotJson`. Sensitivity is metadata,
not a separate type or encryption mechanism, so it can be applied to strings,
numbers, dates, or JSON values.

Definitions are strict, so that a mistake cannot switch off a protection:

- The properties are `name`, `type`, `defaultValue`, `value`, `mustHaveValue`,
  `readOnly`, `writeOnce` and `sensitive`, in this exact case. Another property
  (`"sensative"`, `"comment"`) or a repeated one makes the load fail.
- A flag is `true` or `false`, without quotes.
- If an item has `defaultValue` and `value`, `defaultValue` is used.

## Typical workflow

Use the bag in distinct initialization and processing phases:

1. **Define the contract.** Preload `InitialItemsJson` at design time, or call
   `PopulateInitialItemsJsonTemplate` and replace its blank `name` with the
   fields your automation expects. The template action selects
   `DesignTimeJson` automatically.
2. **Initialize once.** Call `Initialize` during project startup. It validates
   every definition and, with the default `SealAfterInitialization = True`,
   moves the component to `Ready`. An initialization failure leaves the active
   bag unchanged and returns an actionable `message`.
3. **Populate values.** During transaction processing, use `SetString`,
   `SetDecimal`, `SetJson`, or `SetValue` to update existing definitions. A
   misspelled name or wrong type fails instead of silently creating a new item.
4. **Validate before handoff.** Call `ValidateRequiredValuesPresent` before
   submitting, saving, or passing work to another system. It reports whether
   every definition marked `mustHaveValue` has a non-null/non-empty value and
   returns the missing names as JSON.
5. **Reuse for the next transaction.** Call `ResetValues` to restore defaults,
   clear mutable values, and reset write-once fields while keeping the sealed
   schema. Then populate the next transaction using the same contract.

For dynamic schemas, use `BeginInitialization`, one or more `SetTypedValue` or
`Load*` methods, and `CompleteInitialization`. Those changes are staged and
published atomically; `CancelInitialization` discards them.

## Methods

### Initialization

Examples and limits: [Initialization](Documentation/Initialization.md)

| Method | Signature | Description |
|---|---|---|
| `Initialize` | `bool Initialize(out int loadedCount, out string message)` | Atomically loads the selected design-time source and optionally seals it. |
| `BeginInitialization` | `bool BeginInitialization(bool clearExisting, out string message)` | Starts a staged schema transaction, either empty or copied from the active bag. |
| `SetTypedValue` | `bool SetTypedValue(string name, DataContractValueType valueType, string value, out string message)` | Defines or updates one staged item using invariant text. |
| `LoadTypedJson` | `bool LoadTypedJson(string typedJson, DataContractConflictPolicy conflictPolicy, out int addedCount, out int replacedCount, out int skippedCount, out string message)` | Atomically loads explicit typed definitions into staging. |
| `LoadJsonObject` | `bool LoadJsonObject(string jsonObject, DataContractConflictPolicy conflictPolicy, out int addedCount, out int replacedCount, out int skippedCount, out string message)` | Infers definitions from a flat JSON object and loads them atomically. |
| `LoadDataTable` | `bool LoadDataTable(DataTable table, DataContractConflictPolicy conflictPolicy, out int addedCount, out int replacedCount, out int skippedCount, out string message)` | Loads conventional `Name`, `Type`, `Value`, and optional flag columns. |
| `LoadDataTableMapped` | `bool LoadDataTableMapped(DataTable table, string nameColumn, string typeColumn, string valueColumn, string mustHaveValueColumn, string readOnlyColumn, string writeOnceColumn, string sensitiveColumn, DataContractConflictPolicy conflictPolicy, out int addedCount, out int replacedCount, out int skippedCount, out string message)` | Loads definitions from explicitly mapped columns. |
| `CompleteInitialization` | `bool CompleteInitialization(out int itemCount, out string message)` | Atomically publishes staging and enters `Ready`. |
| `CancelInitialization` | `bool CancelInitialization(out int discardedCount, out string message)` | Discards staging and preserves the last active bag. |
| `PopulateInitialItemsJsonTemplate` | `bool PopulateInitialItemsJsonTemplate(out string message)` | Design-time helper that fills `InitialItemsJson` with an editable one-row, all-fields template and selects `DesignTimeJson`. |

### Set

Examples and limits: [Set](Documentation/Set.md)

| Method | Signature | Description |
|---|---|---|
| `SetValue` | `bool SetValue(string name, string value, out string message)` | Parses invariant text using an existing item's declared type. Never creates or retypes. |
| `SetString` | `bool SetString(string name, string value, out string message)` | Sets an existing `String` item. |
| `SetBoolean` | `bool SetBoolean(string name, bool value, out string message)` | Sets an existing `Boolean` item. |
| `SetInt32` | `bool SetInt32(string name, int value, out string message)` | Sets an existing `Int32` item. |
| `SetInt64` | `bool SetInt64(string name, long value, out string message)` | Sets an existing `Int64` item. |
| `SetDecimal` | `bool SetDecimal(string name, decimal value, out string message)` | Sets an existing `Decimal` item. |
| `SetDouble` | `bool SetDouble(string name, double value, out string message)` | Sets an existing `Double` item. |
| `SetDateTime` | `bool SetDateTime(string name, DateTime value, out string message)` | Sets an existing `DateTime` item. |
| `SetJson` | `bool SetJson(string name, string valueJson, out string message)` | Validates and sets an existing `Json` item. |
| `SetNull` | `bool SetNull(string name, out string message)` | Clears an existing mutable item without changing its declared type. |
| `SetFromJsonObject` | `bool SetFromJsonObject(string valuesJson, DataContractUnknownNamePolicy unknownNamePolicy, out int updatedCount, out int skippedCount, out string message)` | Atomically maps JSON properties to existing definitions. |
| `SetFromDataRow` | `bool SetFromDataRow(DataTable table, int rowIndex, DataContractUnknownNamePolicy unknownNamePolicy, out int updatedCount, out int skippedCount, out string message)` | Atomically maps one row's column names to existing definitions. |

### Get

Examples and limits: [Get](Documentation/Get.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetValue` | `bool TryGetValue(string name, out bool found, out DataContractValueType valueType, out string value, out string message)` | Gets any value as invariant text with its declared type. |
| `TryGetString` | `bool TryGetString(string name, out bool found, out string value, out string message)` | Gets a `String` item. |
| `TryGetBoolean` | `bool TryGetBoolean(string name, out bool found, out bool value, out string message)` | Gets a `Boolean` item. |
| `TryGetInt32` | `bool TryGetInt32(string name, out bool found, out int value, out string message)` | Gets an `Int32` item. |
| `TryGetInt64` | `bool TryGetInt64(string name, out bool found, out long value, out string message)` | Gets an `Int64` item. |
| `TryGetDecimal` | `bool TryGetDecimal(string name, out bool found, out decimal value, out string message)` | Gets a `Decimal` item. |
| `TryGetDouble` | `bool TryGetDouble(string name, out bool found, out double value, out string message)` | Gets a `Double` item. |
| `TryGetDateTime` | `bool TryGetDateTime(string name, out bool found, out DateTime value, out string message)` | Gets a `DateTime` item. |
| `TryGetJson` | `bool TryGetJson(string name, out bool found, out string valueJson, out string message)` | Gets a `Json` item's raw JSON text. |

### Query

Examples and limits: [Query](Documentation/Query.md)

| Method | Signature | Description |
|---|---|---|
| `Contains` | `bool Contains(string name, out bool exists, out string message)` | Checks whether a name is defined. |
| `GetState` | `bool GetState(out DataContractState dataContractState, out int itemCount, out string message)` | Returns lifecycle state and active item count. |
| `GetSnapshotJson` | `bool GetSnapshotJson(out string snapshotJson, out string message)` | Returns typed definitions and values; sensitive values are redacted. |

### Reset

Examples and limits: [Reset](Documentation/Reset.md)

| Method | Signature | Description |
|---|---|---|
| `ResetValues` | `bool ResetValues(out int resetCount, out string message)` | Restores mutable defaults and resets write-once assignment state. |

### Validation

Examples and limits: [Validation](Documentation/Validation.md)

| Method | Signature | Description |
|---|---|---|
| `ValidateRequiredValuesPresent` | `bool ValidateRequiredValuesPresent(out bool ready, out int missingCount, out string missingNamesJson, out string message)` | Reports must-have-value items whose current values are null or empty strings. `True` means that the check ran: the answer is in `ready`. |

## Limits

`MaximumInputCharacters` applies to definition JSON, the definition file, the
JSON of `LoadJsonObject` and `SetFromJsonObject`, and the text of one value
that is not a `String` (also in a table cell). A longer text is refused before
it is parsed, and reading a file stops at the limit. JSON can be nested 64
levels deep.

`String` values and the number of table rows have no size limit: the automation
has them in memory already. `MaximumItems` limits the number of items.

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **While an initialization is open, the contract is not ready.** The getters,
  the setters, `Contains`, `GetSnapshotJson`, `ResetValues` and
  `ValidateRequiredValuesPresent` return `False` until `CompleteInitialization`
  or `CancelInitialization`, also for a contract that was ready before.
- **Messages do not show values.** When a value cannot be converted, `message`
  has the name of the item and the declared type. Names of items and columns are
  shown, up to 256 characters on one line, so do not use a secret as a name.
- **The getters return sensitive values as they are**, and values are plain text
  in memory. Do not write the result of a getter to a log.
- **Sealing is a guard against mistakes, not a lock.** `BeginInitialization` works
  on a sealed contract, and can then replace items, also read-only ones.
- **Most properties throw** when they are set to a value that is not valid, after
  initialization has started, or after `Dispose`. A property cannot return `False`.
  `MaximumInputCharacters` never throws and can change at any time.
- **Initialization defines the contract.** Definition operations target staging;
  `CompleteInitialization` publishes the entire schema atomically. Runtime
  setters require `Ready` state, an existing name, and the declared type.
- **Design-time preload is explicit.** Properties are assigned after component
  construction, so an automation calls `Initialize` once during project startup
  to validate and publish them with a routable result/message.
- **Bulk operations are atomic.** A malformed value, unknown name under `Fail`,
  type mismatch, capacity failure, or immutable target leaves all values from
  that call unchanged.
- **Type conversion is strict and culture-independent.** A value that does not
  fit is refused. The rules are in
  [How text and cells are converted](Documentation/Set.md#how-text-and-cells-are-converted).
- **Missing values are normal results.** A typed getter returns `True` with
  `found == False`; a present item of the wrong type returns `False` with a
  message.
- **Read-only, write-once, must-have-value, and sensitive are enforced metadata.** Use
  snapshots only for diagnosis. Numbers appear as text and can fail on import.
  JSON loads refuse to store `***` for a sensitive item. `KeepExisting` can
  skip a masked string and preserve its real value.
- **DataTable methods are optional bridges.** JSON methods keep ordinary Pega
  workflows scalar and proxy-free when no table already exists.
- **Each component owns one in-memory bag.** There is no persistence,
  cross-runtime sharing, automatic logging, expression evaluation, or arbitrary
  object storage. Disposal clears active and staged values.
- **Members with their own limits.** Read them before you use the member:
  - Properties: [`MaximumItems`](Documentation/Properties.md#maximumitems), [`CaseSensitiveNames`](Documentation/Properties.md#casesensitivenames), [`InitialItemsJson`](Documentation/Properties.md#initializationsource-initialitemsjson-initialitemsfilepath), [`InitialItemsFilePath`](Documentation/Properties.md#initializationsource-initialitemsjson-initialitemsfilepath), [`InitializationSource`](Documentation/Properties.md#initializationsource-initialitemsjson-initialitemsfilepath), [`MaximumInputCharacters`](Documentation/Properties.md#maximuminputcharacters), [`SealAfterInitialization`](Documentation/Properties.md#sealafterinitialization)
  - Initialization: [`Initialize`](Documentation/Initialization.md#initialize), [`BeginInitialization`](Documentation/Initialization.md#begininitialization), [`SetTypedValue`](Documentation/Initialization.md#settypedvalue), [`LoadTypedJson`](Documentation/Initialization.md#loadtypedjson), [`LoadJsonObject`](Documentation/Initialization.md#loadjsonobject), [`LoadDataTable`](Documentation/Initialization.md#loaddatatable-loaddatatablemapped), [`LoadDataTableMapped`](Documentation/Initialization.md#loaddatatable-loaddatatablemapped), [`CompleteInitialization`](Documentation/Initialization.md#completeinitialization), [`CancelInitialization`](Documentation/Initialization.md#cancelinitialization), [`PopulateInitialItemsJsonTemplate`](Documentation/Initialization.md#populateinitialitemsjsontemplate)
  - Set: [`SetValue`](Documentation/Set.md#setvalue), [`SetString`](Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime), [`SetBoolean`](Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime), [`SetInt32`](Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime), [`SetInt64`](Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime), [`SetDecimal`](Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime), [`SetDouble`](Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime), [`SetDateTime`](Documentation/Set.md#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime), [`SetJson`](Documentation/Set.md#setjson), [`SetNull`](Documentation/Set.md#setnull), [`SetFromJsonObject`](Documentation/Set.md#setfromjsonobject), [`SetFromDataRow`](Documentation/Set.md#setfromdatarow)
  - Get: [`TryGetValue`](Documentation/Get.md#trygetvalue), [`TryGetString`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson), [`TryGetBoolean`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson), [`TryGetInt32`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson), [`TryGetInt64`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson), [`TryGetDecimal`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson), [`TryGetDouble`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson), [`TryGetDateTime`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson), [`TryGetJson`](Documentation/Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson)
  - Query: [`Contains`](Documentation/Query.md#contains), [`GetState`](Documentation/Query.md#getstate), [`GetSnapshotJson`](Documentation/Query.md#getsnapshotjson)
  - Reset: [`ResetValues`](Documentation/Reset.md#resetvalues)
  - Validation: [`ValidateRequiredValuesPresent`](Documentation/Validation.md#validaterequiredvaluespresent)
