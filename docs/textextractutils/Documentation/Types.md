# Types

Every field (and every table column) has a **type**, chosen from the `FieldType` drop-down. The type decides three things:

1. **What is captured.** The label says where the value is; the type picks the value out of the text there. It takes the first part that looks
   like a value of that type, so `Invoice No: INV-7 (reissued)` gives the code `INV-7`, and `Total: EUR 1.234,50 incl. VAT` gives the amount
   `1234.50`.
2. **Whether it is valid.** Text is there, but it is not a value of the type (`n/a` for an amount, `31/02/2026` for a date): the field is
   `InvalidValue`, and `raw` shows the text.
3. **The normalized form returned in `value`.** Numbers use a dot for decimals and no grouping, dates are `yyyy-MM-dd`, and IBANs have no
   spaces. Downstream steps get the same form whatever the document looked like, and nothing depends on the machine's culture.

`raw` is always the captured part exactly as it appeared in the text.

## Choosing a type

| Type | Use it for | `value` looks like | Also set |
|---|---|---|---|
| `Text` | Names, addresses, descriptions, anything free-form | the text, trimmed | |
| `Code` | Invoice, order, policy, customer and reference numbers | `INV-2026-0042` | |
| `Integer` | Counts and quantities | `1234` | decimal style |
| `Decimal` | Measurements, rates, unit prices without a currency | `1234.5600` | decimal style |
| `Amount` | Money: totals, balances, amounts due | `1234.50` (currency in the result JSON) | decimal style |
| `Percentage` | VAT rates, discounts, interest rates written with `%` | `12.5` | decimal style |
| `Date` | Invoice dates, due dates, dates of birth | `2026-09-26` | date formats |
| `Email` | Contact and reply-to addresses | `Jane.Doe@example.com` | |
| `Iban` | Bank account numbers | `DE89370400440532013000` | |

When in doubt between `Text` and `Code`: use `Code` for an identifier that is one word (it stops at the first space, so trailing words are left
out), and `Text` for anything that may contain spaces. Between `Decimal` and `Amount`: use `Amount` for money, since it also accepts a currency
and accounting negatives.

**Decimal style** (`DotDecimal` or `CommaDecimal`) matters only for `Integer`, `Decimal`, `Amount` and `Percentage`; the builder methods
ignore it for other types, and a JSON template may not give them one.
**Date formats** apply only to `Date`, and must be left empty for every other type.

## The types

### `Text`

Any text. `value` is the whole text where the value sits, trimmed: for `SameLine`, the rest of the line up to the next label of any field on
that line, its own labels included (see [Labels](Labels.md)).
A `Text` field is never `InvalidValue`; it is `MissingValue` only when there is nothing there. Use it for supplier names, subjects,
descriptions and payment terms (`Net 30 days`).

### `Code`

One identifier: letters, digits and `-` `/` `.` `_`, with no spaces. Capture starts at the first letter or digit (a leading quote or bracket is
skipped) and stops at the first other character, so `INV-2026-0042 (reissued)` gives `INV-2026-0042`. A full stop that ends a sentence is
dropped (`INV-2026-0042.` gives `INV-2026-0042`). Letter case is kept. The value is `InvalidValue` when the text does not start with a code.

### `Integer`

A whole number, optionally with a sign, read in the field's decimal style: `1,234 units` gives `1234` with `DotDecimal`, and `1.234.567`
gives `1234567` with `CommaDecimal`. A number with a fraction (`12.50`) is `InvalidValue`, never rounded or cut.

### `Decimal`

A number that may have decimals, read in the field's decimal style. `value` keeps the decimals exactly as written (`1,234.5600` gives
`1234.5600`), with a dot before the decimals and no grouping. Nothing is rounded.

### `Amount`

A money amount: a number in the field's decimal style, optionally with a currency and a negative sign.

- The currency may be a symbol (`$`, `€`, `£`) or a three-letter code in capitals (`EUR`, `USD`), before or after the number, with nothing
  but spaces between. It is not part of `value`; the result JSON reports it as `currency` (null when there is none). An amount without a currency is fine.
- An amount is negative by a leading minus, a trailing minus (`12.00-`) or accounting parentheses (`(12.00)`); `value` then starts with `-`.
- `value` keeps the decimals as written: `$1,234.50` gives `1234.50`, and `1.234,50 EUR` gives `1234.50` with `CommaDecimal`.

### `Percentage`

A number followed by `%` (a space before it is allowed), read in the field's decimal style. `value` is the number without the `%`: `12.5 %`
gives `12.5`. A number without `%` (`12.5 percent`) is `InvalidValue`, so a percentage is never confused with a plain number next to it.

### `Date`

A calendar date, read with the field's **date formats** and returned as `yyyy-MM-dd`.

- Formats are built from `yyyy`, `MM`, `dd`, separators and quoted literals. Give one or more, separated by `|` in the builder methods
  (`dd/MM/yyyy|yyyy-MM-dd`) or as an array in JSON. The earliest date in the text wins, whichever of the formats it is written in. With no
  formats the field reads `yyyy-MM-dd`.
- The date must exist: `2023-02-29` is `InvalidValue`. So is a date written in a format the field was not given.
- Formats are checked when the field is added, so a typo in a format is refused there, not discovered during extraction. The machine's
  regional settings never change how a date is read.

### `Email`

The first email address in the text. The domain is returned in lower case and the part before `@` as written:
`write to Jane.Doe@Example.COM` gives `Jane.Doe@example.com`. An address without a domain ending (`jane@localhost`) is `InvalidValue`.

### `Iban`

An international bank account number: two letters, two check digits and the account, 15 to 34 characters, with spaces allowed between groups.
It is checked with the IBAN checksum (mod 97), so a mistyped or misread digit is caught as `InvalidValue` instead of being passed on. `value`
is in upper case without spaces: `DE89 3704 0044 0532 0130 00` gives `DE89370400440532013000`. An IBAN-shaped word that fails the check does
not stop a valid IBAN later in the text.

- Each country has one IBAN length, and only that length is accepted. So a reference after the IBAN (`... 0130 00 REF 1091`) is never taken as a
  part of it. The lengths are those of the SWIFT IBAN registry (89 countries).
- For a country that is not in that list, every length is tried. When more than one length passes the check, the value is `InvalidValue`.
- **The check shows that an IBAN is well formed, not whose it is.** Before a payment, compare it with the IBAN in your own supplier record.

## Characters that can change a value

These rules apply to every type except `Text`. A person must look at such a value, so the result is `InvalidValue`, and `raw` shows the text.

- **Raised, lowered and circled characters, and fractions.** `100¹` is not 1001, and `2½` is not 21. When such a character touches the value or is
  inside it, the value is refused. This is also true for a footnote mark directly after a total. A fraction after a space (`100 ½`) is refused too.
- A footnote mark after a space (`100 ¹`) or at a word (`net¹ 100`) does not touch the number: both give `100`.
- **Table borders.** A `|` next to a digit can be a border or a misread 1. A pair of borders is not a part of the value: `|100|` gives `100`. A
  single one (`100|`) is refused, and so is a number with a `|` between two digits (`100|200`, `2|6`).
- **A letter at the edge of a number.** `100l` can be 1001, or 100 litres. A number that starts or ends with `I` or `l`, or ends with a small `o`
  (it can be a degree sign), is refused.
- **A dot at half height between two digits.** `100·50` can be 100.50, so it is refused. With spaces around the dot (`100 · 50`) the value is `100`.
- **Two kinds of thousands separators in one number.** `1,234 567.00` can be two numbers, so it is refused.
- **A letter that `Email` does not read.** `éric@example.com` is refused, because `ric@example.com` can be another person. This applies to each letter
  outside `A` to `Z`, also when text in such letters touches the address (`邮箱a@example.com`), to a character that cannot be read (`�`), and to the
  signs `'` `&` `#` `!` `$` `*` `^` `~` and the backtick inside the name (`o'brien@example.com`). Quotes around an address (`'john@example.com'`)
  and `=` `|` `/` `:` `?` in front of it (`mailto:a@example.com`) are not a part of it.
- **Digits that the screen shows in reverse order**, after the invisible character U+202E, are refused up to the end of the paragraph.
- **Other invisible characters** are ignored: they do not split a number. `raw` keeps them.
- **A character that cannot be read**, between two digits of a number, makes the number `InvalidValue`.

A refused value ends the search: `100l 5.00` does not give `5.00`.

**In a pattern field, your pattern decides where the value ends.** `(?<value>\d+)` still reads `100` from `100l`, and `(?<value>[a-z]+@[a-z.]+)`
still reads `ric@example.com` from `éric@example.com`. Capture the whole text (`Total: (?<value>.+)`) to let the type see it. Raised characters,
fractions, a single `|` and a dot at half height are seen also when the pattern stops in front of them.

Full-width letters and digits, ligatures (`ﬁ`) and mathematical letters and digits are other ways to write the ordinary ones, and are read as these.
A `Text` field is never refused: there `m²` gives `m2`.

## Rules shared by the number types

These apply to `Integer`, `Decimal`, `Amount` and `Percentage`.

- Numbers are read only in the field's **decimal style**, one per field and never guessed:
  - `DotDecimal` (the default): `1,234.56`, grouping with `,`, a space or `'`.
  - `CommaDecimal`: `1.234,56`, grouping with `.`, a space or `'`.
- Thousands must be groups of three. A number that only makes sense in the other style (`1.234,56` under `DotDecimal`) is `InvalidValue`,
  never read as part of itself. One number has one kind of separator. A space followed by something other than three digits separates two numbers (`5 12/03` gives 5).
- The value must fit .NET's `decimal` exactly (up to about 29 significant digits and 28 decimals; leading and trailing zeros do not count).
- **A space before three digits is always grouping.** A quantity 2 and a price 100.00 next to each other (`2 100.00`) give `2100.00`. If your text can
  have two numbers there, read them as columns of a [table](Tables.md), or compare the total with your order.
- **OCR repair** in numbers and dates: `O` is read as 0 and `I` or `l` as 1, but only right next to a real digit (`2O26` is 2026;
  `ORDER 12` and `O 12` are not changed). In a number, `I` or `l` must stand between its digits (`1l0` is 110; `100l` and `l00` are refused). `raw` keeps
  what OCR produced.

## Examples

| Type | Style or formats | Text | value |
|---|---|---|---|
| `Text` | | `Net 30 days` | `Net 30 days` |
| `Code` | | `INV-2026-0042.` | `INV-2026-0042` |
| `Code` | | `PX/00_12 (reissued)` | `PX/00_12` |
| `Integer` | `DotDecimal` | `1,234 units` | `1234` |
| `Integer` | `CommaDecimal` | `1.234.567` | `1234567` |
| `Decimal` | `DotDecimal` | `1,234.5600` | `1234.5600` |
| `Decimal` | `CommaDecimal` | `0,5` | `0.5` |
| `Amount` | `DotDecimal` | `$1,234.50` | `1234.50` |
| `Amount` | `DotDecimal` | `(12.00)` | `-12.00` |
| `Amount` | `DotDecimal` | `12.00- USD` | `-12.00` |
| `Amount` | `CommaDecimal` | `1.234,50 EUR` | `1234.50` |
| `Amount` | `DotDecimal` | `EUR   12.00` | `12.00` |
| `Amount` | `DotDecimal` | `\|100\|` | `100` |
| `Amount` | `DotDecimal` | `100 ¹` | `100` |
| `Amount` | `DotDecimal` | `net¹ 100` | `100` |
| `Amount` | `DotDecimal` | `2 100.00` | `2100.00` |
| `Amount` | `DotDecimal` | `100 · 50` | `100` |
| `Integer` | `DotDecimal` | `1l0` | `110` |
| `Integer` | `DotDecimal` | `2O26` | `2026` |
| `Percentage` | `DotDecimal` | `12.5 %` | `12.5` |
| `Date` | `dd/MM/yyyy` | `due 26/09/2026` | `2026-09-26` |
| `Date` | `dd/MM/yyyy\|yyyy-MM-dd` | `2026-09-26` | `2026-09-26` |
| `Email` | | `write to Jane.Doe@Example.COM` | `Jane.Doe@example.com` |
| `Email` | | `mailto:a@example.com` | `a@example.com` |
| `Email` | | `'john@example.com'` | `john@example.com` |
| `Iban` | | `DE89 3704 0044 0532 0130 00` | `DE89370400440532013000` |
| `Iban` | | `DE89 3704 0044 0532 0130 00 REF 1091` | `DE89370400440532013000` |

## Refused (InvalidValue)

| Type | Style or formats | Text | Why |
|---|---|---|---|
| `Integer` | `DotDecimal` | `12.50` | an Integer has no fraction |
| `Decimal` | `DotDecimal` | `1.234,56` | written in the other style: refused, never read as 1.234 |
| `Integer` | `DotDecimal` | `1,23` | thousands must be groups of three |
| `Percentage` | `DotDecimal` | `12.5 percent` | a percentage needs `%` |
| `Date` | `yyyy-MM-dd` | `2023-02-29` | not a real date |
| `Date` | `yyyy-MM-dd` | `26/09/2026` | not in the field's formats |
| `Email` | | `jane@localhost` | no domain ending |
| `Iban` | | `DE89 3704 0044 0532 0130 01` | the check digits do not match |
| `Amount` | `DotDecimal` | `100¹` | a raised character touches the number |
| `Amount` | `DotDecimal` | `2½` | a fraction |
| `Amount` | `DotDecimal` | `100 ½` | a fraction after the number |
| `Amount` | `DotDecimal` | `100\|` | a single border, or a misread 1 |
| `Amount` | `DotDecimal` | `100\|200` | a border between two numbers, or a misread 1 |
| `Integer` | `DotDecimal` | `2\|6` | a border, or a misread 1 |
| `Amount` | `DotDecimal` | `100l` | a misread digit, or a unit |
| `Amount` | `DotDecimal` | `100l 5.00` | the first number is refused, and the later one never takes its place |
| `Integer` | `DotDecimal` | `l00` | a border, or a misread 1 |
| `Amount` | `DotDecimal` | `100·50` | the dot can be a decimal sign |
| `Amount` | `DotDecimal` | `1,234 567.00` | two kinds of thousands separators |
| `Email` | | `éric@example.com` | a letter that `Email` does not read |
| `Email` | | `o'brien@example.com` | a sign that `Email` does not read |
| `Date` | `yyyy-MM-dd` | `2026-12-3¹` | a raised character in the date |
| `Code` | | `INV-7¹` | a raised character touches the code |
