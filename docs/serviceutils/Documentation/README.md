# ServiceUtils Documentation

Real-world usage examples and limits for every method on the `ServiceUtils`
component, organized by the same categories used in the source code and the
top-level [README](../README.md).

- [Query](Query.md) — checking whether a service exists, its status, its startup type, and listing or finding services
- [Control](Control.md) — starting, stopping, restarting, pausing, resuming, and waiting on a service
- [Configuration](Configuration.md) — changing a service's startup type

To find a method by what it does, start at the [cross-reference](../../../CrossReference.md#serviceutils).

All examples assume a `ServiceUtils` instance named `svc`, as it would appear
dropped onto a Pega Robot Studio automation's design surface (or instantiated
directly: `var svc = new ServiceUtils();`).
