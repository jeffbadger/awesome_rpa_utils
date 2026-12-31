# Extraction safety

[Find a method](../../../CrossReference.md#archiveutils) · [Exact signatures](../README.md#extract) · [All pages](README.md)

An archive from another party can try to write outside your folder, to fill your disk, or to replace a file that you
checked. This page says what the extract methods refuse, and what they cannot see.

It is about these five methods: [`ExtractArchive`](CreateExtract.md#extractarchive),
[`ExtractArchiveSimple`](CreateExtract.md#extractarchivesimple), [`ExtractSingleFile`](CreateExtract.md#extractsinglefile),
[`ExtractFirstMatchingFile`](CreateExtract.md#extractfirstmatchingfile) and
[`ExtractArchiveWithPassword`](CreateExtract.md#extractarchivewithpassword). "The plain methods" are the first four.

**On this page:** [Names that leave the destination](#names-that-leave-the-destination) · [Links below the destination](#links-below-the-destination) · [Two entries that reach one file](#two-entries-that-reach-one-file) · [Duplicate entry names](#duplicate-entry-names) · [Size and ratio limits](#size-and-ratio-limits) · [The limit of 10,000 entries](#the-limit-of-10000-entries) · [When an extraction fails](#when-an-extraction-fails) · [Encrypted entries in the plain methods](#encrypted-entries-in-the-plain-methods)

## Names that leave the destination

An entry can have a name such as `../../evil.txt`, or a full path. .NET's per-entry extraction API does not reject such a
name on its own: this was tested, not assumed. So protection against it ("zip-slip") is built into every extract method,
and not a separate call that you must remember. Each name goes through one shared check before a single byte is written.

- A name that leads outside the destination, or that is a full path, fails the call. The check of the destination is
  case-sensitive.
- On Windows, every extract method rejects any name with `:` (an NTFS stream).
- On Windows, `ExtractArchive` does not change characters that a file name cannot hold (such as `:` or `?`) to `_`. An
  archive with such a name fails. Earlier versions changed them.

## Links below the destination

If a folder between the destination and a file or folder entry is a symbolic link or a junction, the call fails with a
message, before the first write. Nothing is written outside the destination.

- The destination itself may be a link.
- A cloud-synced folder is not refused. It is a reparse point, but not a link.
- **Behavior change:** an automation that extracted into a tree with links or junctions below the destination now fails.
- **Race that remains:** the check runs before the first write and again before each one. A link that another program makes
  between the last check and the write is not detected. Neither the check nor the clean-up writes or deletes outside the
  destination.

## Two entries that reach one file

The check of [duplicate names](#duplicate-entry-names) predicts from the names which entries collide. Some aliases cannot be
seen in a name, such as an 8.3 name or a hard link. So the code that writes the files also finds two entries that reach one
file, and fails the call.

- With `overwrite: true`, two existing targets with one file identity fail the call before any old file is replaced. So two
  hard links to one file are rejected.
- A symbolic link to a file is not such an alias. With `overwrite: true`, a link at a target is replaced by a normal file.
  What it pointed to is not changed, also when that is another target or a file outside the destination.
- A new file never replaces a file that appeared in the meantime: the call fails and is rolled back.
- Old files are replaced last, after all new files are written.
- Messages that name the files show them [escaped](../README.md#notes--caveats).

## Duplicate entry names

When two file entries would extract to the same file, all five methods return `false` and write nothing. This is also true
for `ExtractSingleFile` and `ExtractFirstMatchingFile` when the entry that you ask for is itself unique. The message names
both entries.

The reason: one method could give the first duplicate and another the last. Then content that you checked through one method
could differ from what another one writes.

Names count as the same when they differ only in:

- case
- `\` and `/`
- `./`, `//` or `..` segments
- trailing dots or spaces
- characters that Windows does not allow in a file name (`:*?"<>|`, compared as `_`)

More rules:

- On Linux, `\` is checked both as a separator and as a plain character. On Windows it is only a separator, so
  `invoice.txt` and `a\b/../invoice.txt` are two files there.
- A name that cannot be resolved (too long, or outside the destination) is skipped in this comparison. Every extract
  method rejects such an entry when it must write it.
- A segment that looks like a Windows short name (`PROGRA~1`, `LONGNA~1.TXT`) is rejected when its folder holds another
  entry.
- Repeated folder entries are allowed.

[`ListArchiveContentsJson`](Inspect.md#listarchivecontentsjson) still lists every entry of such an archive.

## Size and ratio limits

A small archive can expand to fill a disk (a "zip bomb"). Two limits protect against it: the total size after extraction,
and the compression ratio of one entry.

| Value | Meaning |
|---|---|
| `0` | The default limit: 1 GiB, 100:1, and 10,000 entries |
| Negative, such as `-1` | No limit |
| Positive | Your limit |

An unset Pega number is `0`, so it cannot turn a check off by mistake.

1. **Before extraction**, the limits are checked against the sizes that the archive declares (`Length` and
   `CompressedLength`). If one is exceeded, nothing is extracted.
2. **During extraction**, every extract method counts the bytes that it really writes. It fails as soon as an entry passes
   its declared size, or the total passes the total limit. It also fails when an entry is shorter than declared.

**An archive can lie about its sizes, and .NET 8 and .NET 10 differ then.** The plain methods used to rely on .NET to stop
at the declared size, and that holds on .NET 10 only. This was measured on both, with an entry that is stored without
compression, declares 1,000 bytes and holds 10 MB:

| | Before the bytes were counted | Now |
|---|---|---|
| .NET 8 | Passed a 1 MB limit and wrote 10 MB | The call fails |
| .NET 10 | .NET stops at 1,000 bytes | The same: the call succeeds, with a file of the declared size |

To detect such an archive on .NET 10, use [`ValidateArchiveCrc`](Validate.md#validatearchivecrc).

## The limit of 10,000 entries

An archive of many empty files passes every size limit. So `ExtractArchive`, `ExtractArchiveSimple` and
`ExtractArchiveWithPassword` reject an archive with more than 10,000 entries, before they create any file or folder. The
message names the limit.

- Files and folder entries both count.
- The files and folders that the archive would create are held to the same limit. Parent folders with no entry of their own
  count too, once each, by exact case. Otherwise a few entries with very deep names could create many folders.
- To extract a real archive of more than 10,000 entries, use `maxEntryCount`. See
  [`ExtractArchive`](CreateExtract.md#extractarchive).
- **Behavior change:** earlier versions extracted such an archive.

The limit does not cover:

- the memory to read the entry list in the plain methods. .NET reads the list in full before the entries can be counted:
  about 600 bytes for each entry, so it is bounded by the size of the archive file.
- the methods that do not extract the whole archive: extract one file, inspect, validate, update and merge.

## When an extraction fails

Each entry is written to a temp file, and moved into place only when it is complete and passed its checks. If the call fails, every file and
folder that it created is removed, and the file that the failed entry would replace keeps its old content. Examples are an
unreadable entry, an existing file with `overwrite: false`, a name that leaves the destination, or a wrong password.

Two limits:

- With `overwrite: true`, a file that an earlier entry of the same call already replaced cannot be restored.
- Clean-up never deletes through a link in the destination. So a file stays when it was written through a link that another
  program made during the call.

## Encrypted entries in the plain methods

**`ExtractArchive` and `ExtractArchiveSimple` refuse an archive containing an encrypted file before writing anything.**
They return `false` and name the encrypted entry in the message. This includes files stored without compression.
The check uses the encryption flag in the ZIP central directory.

`ExtractSingleFile` and `ExtractFirstMatchingFile` check only the selected file. You can extract a plain file
from a mixed archive. If the first match is encrypted, the call fails without trying later matches.

`MergeArchives` refuses encrypted files in either input. Extraction and merge accept empty folder entries
marked as encrypted. `RenameArchiveEntry` reads the source entry and refuses it if encrypted, even for a folder.

For an archive where every file is encrypted, see [ExtractArchiveWithPassword](CreateExtract.md#extractarchivewithpassword).
It refuses mixed archives and requires explicit permission for legacy ZipCrypto (`allowLegacyZipCrypto`).
