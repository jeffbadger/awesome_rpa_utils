# Initialization

[Find a method](../../../CrossReference.md#datacontractutils-initialization) · [Exact signatures](../README.md#initialization) · [All pages](README.md)

Define which items the contract has, one time, before the automation uses them.

There are two ways:

- **Fixed items:** put the definitions in [`InitialItemsJson` or a file](Properties.md#initializationsource-initialitemsjson-initialitemsfilepath), and call [`Initialize`](#initialize) in the project startup automation.
- **Items that you know only at run time:** call [`BeginInitialization`](#begininitialization), then `SetTypedValue`, `LoadTypedJson`, `LoadJsonObject` or a DataTable loader, then [`CompleteInitialization`](#completeinitialization).

> [!WARNING]
> **While an initialization is open, the contract is not ready.** The getters, the setters, `Contains`, `GetSnapshotJson`, `ResetValues` and `ValidateRequiredValuesPresent` then return `false`, also for a contract that was ready before. This ends with `CompleteInitialization` or `CancelInitialization`.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- `SetTypedValue` and the four `Load...` methods work only while an initialization is open. They change a copy (the staged
  items). The active items stay as they are until `CompleteInitialization`.
- A load is all or nothing: when one item is wrong, nothing of that load is kept, and the counts are 0.
- A name has 1 to 256 characters, without spaces before or after it.

**On this page:** [Initialize](#initialize) · [BeginInitialization](#begininitialization) · [SetTypedValue](#settypedvalue) · [LoadTypedJson](#loadtypedjson) · [LoadJsonObject](#loadjsonobject) · [LoadDataTable, LoadDataTableMapped](#loaddatatable-loaddatatablemapped) · [CompleteInitialization](#completeinitialization) · [CancelInitialization](#cancelinitialization) · [PopulateInitialItemsJsonTemplate](#populateinitialitemsjsontemplate) · [Mistakes in a definition](#mistakes-in-a-definition) · [Replace an item](#replace-an-item) · [Names and values](#names-and-values) · [A path that names a pipe](#a-path-that-names-a-pipe)

## Initialize

Loads the definitions from the source that you chose in the properties, and makes the contract ready.

**In:** nothing. It reads [`InitializationSource`, `InitialItemsJson` and `InitialItemsFilePath`](Properties.md#initializationsource-initialitemsjson-initialitemsfilepath).

**Out:** loadedCount

**Example.** The project startup automation calls it once.

```csharp
if (!bag.Initialize(out int loadedCount, out string message))
    Log("The contract is not valid: " + message);
```

**Limits**

- **Nothing is loaded before you call it.** The properties are set after the component is made, so the component cannot load
  the definitions by itself.
- **It works only one time.** After it worked, or after `BeginInitialization`, it returns `false`. When it fails, nothing
  changes: correct the properties and call it again.
- With `InitializationSource` = `None` it loads nothing, and returns `true` with `loadedCount` = 0. The contract is then
  ready and empty: every setter fails.
- With [`SealAfterInitialization`](Properties.md#sealafterinitialization) = `false`, the initialization stays open. Call
  `CompleteInitialization` before you use the items.
- Two definitions with the same name make it fail. See also [Mistakes in a definition](#mistakes-in-a-definition).
- It does not store the mask `***` in a sensitive item. See [Names and values](#names-and-values).
- With a file on a network share, Windows normally signs in to that server with the account of the robot, also when the file
  does not exist. Use only a path that you trust. Read the limits of
  [`InitialItemsFilePath`](Properties.md#initializationsource-initialitemsjson-initialitemsfilepath) first.
- It returns `false` when `InitialItemsFilePath` names a pipe. See [A path that names a pipe](#a-path-that-names-a-pipe).

## BeginInitialization

Opens an initialization, so that you can define items.

**In:** clearExisting. `true` starts with no items, and `false` with a copy of the active items and their values.

**Example.** The fields come from two places. Nothing changes until both are loaded.

```csharp
bag.BeginInitialization(true, out string message);
bool ok = bag.LoadTypedJson(definitionsJson, DataContractConflictPolicy.Fail, out int added, out int replaced, out int skipped, out message)
       && bag.SetTypedValue("RunId", DataContractValueType.String, runId, out message);
if (ok) bag.CompleteInitialization(out int itemCount, out message);
else
{
    Log(message);
    bag.CancelInitialization(out int discarded, out string cancelMessage);
}
```

**Limits**

- **From this call on, the contract is not ready**, also when it was ready before. Every getter and setter returns `false`
  until `CompleteInitialization` or `CancelInitialization`. Do not call it in the middle of a transaction.
- **Sealing is a guard against mistakes, not a lock.** This method works on a sealed contract. You can then replace items,
  also read-only ones.
- With `true`, `CompleteInitialization` removes every old item and its value. `CancelInitialization` brings them back.
- To remove a flag such as `sensitive` from an item, use `true` and define the items again. See
  [Replace an item](#replace-an-item).
- It returns `false` when an initialization is already open.
- After this call, setting a [property](Properties.md) throws. Only `MaximumInputCharacters` can still change.

## SetTypedValue

Defines one item with its type and value, or gives a new value to an item with the same type.

**In:** name, valueType, value (as text)

**Example.** The automation adds one item to an open initialization.

```csharp
bag.SetTypedValue("Total", DataContractValueType.Decimal, "1234.56", out string message);
```

**Limits**

- The value is also the default that [`ResetValues`](Reset.md#resetvalues) brings back.
- It cannot give an item a flag, such as `readOnly` or `sensitive`. Use [`LoadTypedJson`](#loadtypedjson) for that.
- **An item that exists keeps its flags.** To remove a flag, start with `BeginInitialization(true)`. See
  [Replace an item](#replace-an-item).
- It cannot change the type of an item that exists: it returns `false`. `LoadTypedJson` with `Replace` can.
- It changes read-only items too: they are protected only when the contract is ready.
- The text must fit the type, as for [`SetValue`](Set.md#setvalue). The rules are in
  [How text and cells are converted](Set.md#how-text-and-cells-are-converted).
- It returns `false` when a new item would exceed [`MaximumItems`](Properties.md#maximumitems).

## LoadTypedJson

Defines items from JSON that gives the name, the type and the flags of each item.

**In:** typedJson, conflictPolicy. The policy says what happens with a name that exists: `Fail`, `Replace` or `KeepExisting`.

**Out:** addedCount, replacedCount, skippedCount

**Example.** The automation adds two items. One is read-only, and the other must not be shown in a snapshot.

```csharp
string json = """
    [
      { "name": "Source", "type": "String", "defaultValue": "SAP", "readOnly": true },
      { "name": "AccountNumber", "type": "String", "sensitive": true }
    ]
    """;
bag.LoadTypedJson(json, DataContractConflictPolicy.Fail, out int added, out int replaced, out int skipped, out string message);
```

The JSON is an array, or an object `{ "values": [...] }`. Each entry must have `name` and `type`. It can also have
`defaultValue` (or `value`), `mustHaveValue`, `readOnly`, `writeOnce` and `sensitive`.

**Limits**

- An unknown or repeated property, or a flag that is not `true` or `false`, makes the whole load fail. See
  [Mistakes in a definition](#mistakes-in-a-definition).
- **An item that is replaced keeps its flags**, also when the new definition says `false`. See
  [Replace an item](#replace-an-item).
- It refuses to store the mask `***` in a sensitive item, so a snapshot does not destroy the real value. `KeepExisting` can
  skip a masked text and keep the real value. See [Names and values](#names-and-values).
- A number must be a JSON number, not text. So the JSON of [`GetSnapshotJson`](Query.md#getsnapshotjson), which has numbers
  as text, can fail here. Keep the original definitions for import.
- A text with more characters than [`MaximumInputCharacters`](Properties.md#maximuminputcharacters) is refused before it is
  parsed. JSON can be nested 64 levels deep.
- It returns `false` when the items would exceed [`MaximumItems`](Properties.md#maximumitems).

## LoadJsonObject

Defines items from a JSON object with names and values. The types are found from the values.

**In:** jsonObject, conflictPolicy. The policy says what happens with a name that exists: `Fail`, `Replace` or `KeepExisting`.

**Out:** addedCount, replacedCount, skippedCount

**Example.** The answer of a web service becomes the contract.

```csharp
bag.LoadJsonObject("""{ "CustomerId": "C-1", "Total": 12.5, "Lines": [1, 2] }""",
    DataContractConflictPolicy.Fail, out int added, out int replaced, out int skipped, out string message);
```

| JSON value | Type of the item |
|---|---|
| text | `String`, also when it is a date |
| `true`, `false` | `Boolean` |
| a whole number | `Int32`, or `Int64` or `Decimal` when it is larger |
| another number | `Decimal`, or `Double` when it does not fit |
| an object or an array | `Json` |
| `null` | `Null` |

**Limits**

- **The type follows the value of today.** `Total` is `Int32` with `12` and `Decimal` with `12.5`, and the typed getters
  need the exact type. When you know the types, use [`LoadTypedJson`](#loadtypedjson).
- **A `null` makes an item of type `Null`, which can never hold a value.**
- A name must have 1 to 256 characters, without spaces before or after it.
- A whole number must fit in a `Decimal`: otherwise the load fails. Send it as text to keep every digit. Fractions can
  round to about 28 digits.
- The items get no flags. **An item that is replaced keeps the flags that it had.** See [Replace an item](#replace-an-item).
- It refuses to store the mask `***` in an item that is sensitive already.
- A text with more characters than [`MaximumInputCharacters`](Properties.md#maximuminputcharacters) is refused before it is
  parsed. JSON can be nested 64 levels deep.
- It returns `false` when the items would exceed [`MaximumItems`](Properties.md#maximumitems).

## LoadDataTable, LoadDataTableMapped

- `LoadDataTable`: Defines one item for each row of a table with the columns `Name`, `Type` and `Value`. The columns
  `MustHaveValue`, `ReadOnly`, `WriteOnce` and `Sensitive` are optional.
- `LoadDataTableMapped`: Does the same for a table with other column names. You give the name of each column.

**In:** table, conflictPolicy. `LoadDataTableMapped` also has nameColumn, typeColumn, valueColumn, mustHaveValueColumn, readOnlyColumn, writeOnceColumn, sensitiveColumn

**Out:** addedCount, replacedCount, skippedCount

**Example.** The definitions are in an Excel sheet that the automation has read into a table. Use them only when you have a
table already: the JSON methods need no table and no proxy in Robot Studio.

```csharp
bag.LoadDataTable(table, DataContractConflictPolicy.Fail,
    out int added, out int replaced, out int skipped, out string message);

// This sheet has other titles, and no columns for "must have a value" and "write once".
bag.LoadDataTableMapped(table, "Field", "Kind", "Start value", "", "Locked", "", "Secret",
    DataContractConflictPolicy.Fail, out added, out replaced, out skipped, out message);
```

**Limits**

- `LoadDataTable`: **It ignores columns that it does not know**, so a misspelled flag column (`Sensitve`) is not noticed.
  It fails when two columns for one flag differ only in case, such as `Sensitive` and `SENSITIVE`.
- `LoadDataTableMapped`: It fails when a flag column that you name does not exist. Use an empty name for a flag that you do
  not need. If two columns differ only in case, it reads the one with the exact name, and fails when neither has it.
- **An item that is replaced keeps its flags**, also when the new row says `False`. See [Replace an item](#replace-an-item).
- A value cell is first made into text, and then read as for [`SetTypedValue`](#settypedvalue). So a number cell with 1 fails for
  a `Boolean` item, and a `Decimal` cell with `1.0` fails for a whole-number item.
- A cell of a flag column is true or false. An empty cell (a database null) is false, and another text makes the load fail.
- A default DateTime column can lose the mark that a date is UTC. To keep UTC, use an object column or set
  `DateTimeMode` to `Utc` before you add rows.
- They do not recognize the mask `***`. Do not load the values of a snapshot with them.
- The text of a value that is not a `String` can have at most
  [`MaximumInputCharacters`](Properties.md#maximuminputcharacters) characters. The number of rows has no limit of its own,
  but the load returns `false` when the items would exceed [`MaximumItems`](Properties.md#maximumitems).

## CompleteInitialization

Makes the staged items active, all at the same time, and makes the contract ready.

**In:** nothing

**Out:** itemCount

**Example.** All items are defined. From here on, the setters can change values, but cannot make new items.

```csharp
if (!bag.CompleteInitialization(out int itemCount, out string message)) Log(message);
```

**Limits**

- It returns `false` when no initialization is open.
- It does not check if items with `mustHaveValue` have a value. Use
  [`ValidateRequiredValuesPresent`](Validation.md#validaterequiredvaluespresent) for that.

## CancelInitialization

Discards the staged items, and goes back to the last active contract.

**In:** nothing

**Out:** discardedCount

**Example.** One of the loads failed. The automation goes on with the contract that it had.

```csharp
bag.CancelInitialization(out int discardedCount, out string message);
```

**Limits**

- It returns `false` when no initialization is open.
- When there were no active items before, the contract is not ready after it: `GetState` gives `NotInitialized`, and you must
  initialize again.

## PopulateInitialItemsJsonTemplate

Fills [`InitialItemsJson`](Properties.md#initializationsource-initialitemsjson-initialitemsfilepath) with one row that has
every field of a definition, and sets `InitializationSource` to `DesignTimeJson`. It is meant for design time.

**In:** nothing

**Example.** You start with an empty component. After this call, edit the row, and copy it for each item that you need.

```csharp
bag.PopulateInitialItemsJsonTemplate(out string message);
```

**Limits**

- **It replaces what is in `InitialItemsJson`, without a question.**
- The `name` in the row is empty. Fill it in: `Initialize` fails without a name.
- It returns `false` after initialization has started.

## Mistakes in a definition

Definitions are strict, so that a mistake cannot switch off a protection. A definition with an unknown property, a repeated
property, or a flag that is not `true` or `false` makes the whole load fail, and nothing changes. The message names the item
and the property. So `"sensitive":"true"` and `"sensative":true` fail.

The names of the properties need their exact case. If an item has `defaultValue` and `value`, `defaultValue` is used.

For tables, see the limits of [`LoadDataTable` and `LoadDataTableMapped`](#loaddatatable-loaddatatablemapped).

## Replace an item

An item that is replaced keeps its flags (`mustHaveValue`, `readOnly`, `writeOnce`, `sensitive`). The new definition can add
flags, but not remove one, also not with an explicit `false`. This is so for `SetTypedValue` and for the loaders with
`Replace`.

With `KeepExisting`, the item stays as it is, but it becomes sensitive when the new definition is.

To remove a flag, call `BeginInitialization(true)` and define the items again.

## Names and values

- Definitions with the same name in one load follow the conflict policy. With `Replace`, the last one wins.
- Send whole numbers outside the `Decimal` range as text, to keep every digit. A number with an exponent, such as `1e30`, can
  become a `Double`. Decimal fractions can round to about 28 digits.
- For a sensitive item, leave the value out or give the real value. A JSON definition with the snapshot mask `***` fails if
  it would be stored, also when only the old definition says that the item is sensitive. `KeepExisting` skips an item that
  exists. `SetTypedValue`, the table loaders and the setters do not check for the mask.

## A path that names a pipe

A path can name a pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`, and Windows can connect to that
program as soon as something asks for the file. `Initialize` returns `false` when `InitialItemsFilePath` names one.
