# EventLogUtils Documentation

[Find a method](../../../CrossReference.md#eventlogutils) · [Exact signatures](../README.md#methods) · [Notes about the whole component](../README.md#notes--caveats)

An example for every method on the `EventLogUtils` component, with its limits. The pages follow the groups of the
[README](../README.md).

- [Discovery](Discovery.md) — which logs and sources exist, and registering a new source
- [Query](Query.md) — finding, counting, and dumping matching entries, how the filters work, and what the JSON holds
- [Write](Write.md) — writing an audit/log entry from a bot
- [Wait](Wait.md) — polling for a new entry to appear
- [Export](Export.md) — exporting a filtered log to `.evtx` and querying it back

All examples assume an `EventLogUtils` instance named `evtLog`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var evtLog = new EventLogUtils();`). `Logger` stands for your own log.
