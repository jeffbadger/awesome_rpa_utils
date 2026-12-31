# Language

[Find a method](../../../CrossReference.md#ocrutils-language) · [Exact signatures](../README.md#language) · [All pages](README.md)

See which languages the OCR of Windows can read on this computer.

**For every method on this page**

- The methods never throw. The result is `true` or `false`, and `message` says why it is `false`. Only `GetAvailableLanguages` is
  different: it returns the list itself and has **no message**.
- A language is a BCP-47 tag, such as `en-US` or `de-DE`. Use the same tag as `languageTag` in the methods on
  [Plain Text](PlainText.md) and [Structured Results](StructuredResults.md).
- You install a language pack in Windows: Settings > Time & Language > Language & region.

**On this page:** [GetAvailableLanguages](#getavailablelanguages) · [TryGetAvailableLanguages](#trygetavailablelanguages) · [GetAvailableLanguagesDelimited](#getavailablelanguagesdelimited)

## GetAvailableLanguages

Gives the tags of all installed OCR language packs as a list.

**In:** nothing

**Out:** returns the list of tags, **no message**

**Example.** The automation reads German text only when the German pack is installed.

```csharp
var available = ocr.GetAvailableLanguages();
if (available.Contains("de-DE"))
{
    ocr.GetTextFromRegion(0, 0, 800, 200, out string text, out _, languageTag: "de-DE");
}
```

**Limits**

- **An empty list has two meanings:** no OCR language pack is installed, or Windows could not give the list. Use
  [`TryGetAvailableLanguages`](#trygetavailablelanguages) to know which.

## TryGetAvailableLanguages

Gives the same list, and says when Windows could not give it.

**In:** nothing

**Out:** tags

**Example.** The automation checks at the start if this computer can read text at all.

```csharp
if (!ocr.TryGetAvailableLanguages(out List<string> tags, out string message))
{
    Logger.Error($"Could not ask for the OCR languages: {message}");
}
else if (tags.Count == 0)
{
    Logger.Error("No OCR language pack is installed.");
}
```

## GetAvailableLanguagesDelimited

Gives the same tags as one text with a delimiter between them, for designers that cannot use a `List<string>`.

**In:** [delimiter = ","]

**Out:** tags

**Example.** The automation writes the installed languages to its log.

```csharp
if (ocr.GetAvailableLanguagesDelimited(out string tags, out string message))
{
    Logger.Info($"Installed OCR languages: {tags}"); // e.g. "en-US,de-DE,fr-FR"
}

ocr.GetAvailableLanguagesDelimited(out string spaced, out _, delimiter: "; "); // e.g. "en-US; de-DE; fr-FR"
```

**Limits**

- A `null` delimiter gives a comma.
- `true` with an empty text means that no OCR language pack is installed.
