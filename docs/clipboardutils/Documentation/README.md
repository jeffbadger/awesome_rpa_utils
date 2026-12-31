# ClipboardUtils Reference

Every method of the component, each with one sentence, its input and output, an example and its limits.

| Page | What it covers |
|---|---|
| [Properties](Properties.md) | `MaximumClipboardMegabytes`: how much clipboard data one read may copy and all snapshots may hold - and why setting it can stop the automation. |
| [Snapshots](Snapshots.md) | Keeping a copy of everything on the clipboard and putting it back; what a snapshot can and cannot hold; what happens when a clipboard owner does not answer; secrets in a copy. |
| [Paste](Paste.md) | Pasting text without destroying the clipboard; putting text on it; reading it; why `true` from a paste does not prove that the text arrived. |
| [Waiting](Waiting.md) | The sequence number, the formats, and waiting for a copy or a format to appear. |
| [File lists](FileLists.md) | Reading what Explorer copied; putting files on the clipboard to be pasted (copy or move). |
| [History](History.md) | Keeping the last N things copied, reading and searching them, putting one back or discarding it; what is recorded and what is skipped. |

See the component [README](../README.md) for the exact signatures, and
[CrossReference.md](../../../CrossReference.md#clipboardutils) to find a method from a task.

All examples assume a `ClipboardUtils` instance named `clipboard`, as it would appear dropped onto
a Pega Robot Studio automation's design surface (or instantiated directly:
`var clipboard = new ClipboardUtils();`), and a logger named `Logger`.
