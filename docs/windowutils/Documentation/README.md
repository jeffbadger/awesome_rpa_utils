# WindowUtils Documentation

[Find a method](../../../CrossReference.md#windowutils) · [Exact signatures](../README.md)

Real-world usage examples for every method on the `WindowUtils` component, and the limits
of the methods that have them. The pages have the same groups as the [README](../README.md).

- [Enumeration & Lookup](EnumerationAndLookup.md) — finding windows by title/class/process
- [State & Geometry](StateAndGeometry.md) — bounds, title, visibility, show/hide/close
- [Activation & Z-Order](ActivationAndZOrder.md) — focus, always-on-top, wait-for helpers
- [Child Windows](ChildWindows.md) — enumerating and finding controls within a window

All examples assume a `WindowUtils` instance named `window`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var window = new WindowUtils();`). `Logger` stands for
the way in which your automation writes its log.
