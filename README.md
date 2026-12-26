# collation

Sorting text the way a language's dictionary does, for avin. Sorted by code point, `Ångström` and
`Évans` come after `Zuck`; a reader looks for them under A and E in English, and for `Ångström` after Z
in Swedish. This package gives each language its own order, by the Unicode Collation Algorithm
([UTS #10](https://www.unicode.org/reports/tr10/)) with the rules
[CLDR](https://cldr.unicode.org) has for it.

```avin run
import dev.avinlang.collation.Collator

main()
  val names = ["Zuck", "Ångström", "Évans", "Ärlig", "Eriksson"]
  println(names.sorted)
  println(names sortBy Collator("en").key)
  println(names sortBy Collator("sv").key)
```

```text output
[Eriksson, Zuck, Ärlig, Ångström, Évans]
[Ångström, Ärlig, Eriksson, Évans, Zuck]
[Eriksson, Évans, Zuck, Ångström, Ärlig]
```

## Install

The package's module is `dev.avinlang.collation`. A program depends on it in its `avin.hocon`:

```hocon
dependencies {
  collation { git = "github.com/avin-lang/collation", version = "0.0.3" }
}
```

It binds the Sysl package [unicode](https://github.com/sysl-lang/unicode), so building a program that
uses it needs the `sysl` command on the machine, which Homebrew installs along with avin. The program
built needs nothing, and sorts alike on every machine.

## Comparing and keys

A `Collator` holds one language's order. `compare(a, b)` is -1, 0 or 1, and `key(text)` is the text's
place in the order as a value, a `SortKey`:

```avin run
import dev.avinlang.collation.Collator

main()
  val danish = Collator("da")
  println(danish.compare("Zeuthen", "Ærø"))
  println(danish.key("Zeuthen") < danish.key("Ærø"))
  println(["Ærø", "Zeuthen", "Aalborg"] sortWith danish.compare)
```

```text output
-1
true
[Zeuthen, Ærø, Aalborg]
```

- **Keys are the way to sort** more than a few texts: `sortBy` makes each text's key once, and
  comparing two keys compares bytes. `compare` stops at the first difference and makes no key, which
  suits a single question.
- **A key is an immutable value** with an order, equality and a hash. It can be kept, sent to another
  thread, and be the key of a map, where texts the collator holds equal are one key.
- **Keys of one collator, or of two made alike, compare with one another**; keys of different languages
  or options do not. `key.bytes` orders byte by byte, as a database orders a binary column. Bytes kept
  in a file or a database are made again when `collation.unicodeVersion` or `collation.cldrVersion`
  changes. Version 0.0.2 changed the orders of `zh-u-co-unihan`, `ja-u-co-unihan`, `ko-u-co-unihan` and
  `yue-Hant-CN` with neither of them changing, so keys of these kept from 0.0.1 are to be made again.
  Version 0.0.3 corrects two orders of numbers, so keys kept from an earlier version are to be made
  again where they are of a collator with both `kb` and `kn` (`en-u-kb-kn`, `fr-CA-u-kn`), or hold a
  number of 513 digits or more and are of one with `numeric` and punctuation ignored.

Values are sorted by the texts in them, with whatever breaks a tie after:

```avin run
import dev.avinlang.collation.Collator

data Entry(word: string, page: int)

main()
  val swedish = Collator("sv")
  val index = [Entry("öre", 3), Entry("zon", 9), Entry("å", 1), Entry("zon", 2)]
  for e in index.sortBy(e -> (swedish.key(e.word), e.page)) do println(s"${e.word} ${e.page}")
```

```text output
zon 2
zon 9
å 1
öre 3
```

## Languages

A language is named by its BCP 47 tag, in capitals or not: `sv`, `pt-BR`, `zh-Hant`. `Collator(tag)`
is for a tag written in the program, and stops it where the tag is malformed. `Collator.of(tag)` gives a
`Result`, for a tag that comes from elsewhere:

```avin run
import dev.avinlang.collation.Collator

main()
  for tag in ["de-CH", "de-u-co-phonebk", "tlh", "sv--FI"]
    Collator.of(tag) match
      Ok(c) -> println(s"$tag: ${c.locale}, ${c.order}")
      Err(e) -> println(e)
```

```text output
de-CH: root, standard
de-u-co-phonebk: de, phonebook
tlh: root, standard
"sv--FI" is not a language tag: it has an empty part at byte 3
```

- **A language without rules of its own has the common order**, CLDR's root, and `locale` is then
  `root`. That is so for an unknown language, and also for those the common order is right for, such as
  English and German. A tag of a region falls back to its language: `sv-FI` finds `sv`.
- **Some languages have more than one order**, chosen with `-u-co-`: `de-u-co-phonebk` is the German
  phone book, where `Ärger` is read as `Aerger`, and `es-u-co-trad` the Spanish order in which `ch` and
  `ll` are letters. `order` tells which was found; one the language does not have falls back to its
  usual one.
- **Every other keyword CLDR has for collation** works in the tag: `ks`, `ka`, `kb`, `kc`, `kf`, `kn`,
  `kr` and `kv`. `el-u-kr-latn-grek` puts Latin letters before Greek ones.

## An index

An `AlphabeticIndex` divides sorted entries under the headings of a language, as at the end of a book.
`sections` takes texts, and `sectionsBy` any values with a text to list each by:

```avin run
import dev.avinlang.collation.{AlphabeticIndex, IndexGroup}

data Entry(word: string, page: int)

heading(group: IndexGroup) -> string = group match
  IndexGroup.Letter(label, _) -> label
  IndexGroup.Digit -> "0–9"
  IndexGroup.Symbol -> "Symbols"
  IndexGroup.Other -> "Other scripts"

main()
  val entries = [
    Entry("Öland", 3), Entry("Zorn", 9), Entry("Åland", 12), Entry("ABBA", 7), Entry("Zorn", 2),
    Entry("1984", 5), Entry("& Other Stories", 8), Entry("Ωμέγα", 4), Entry("Åre", 1),
  ]
  for tag in ["sv", "en"]
    println(s"--- $tag")
    for section in AlphabeticIndex(tag).sectionsBy(entries sortBy (e -> e.page), e -> e.word)
      println(heading(section.group))
      for e in section.entries do println(s"  ${e.word}, ${e.page}")
```

```text output
--- sv
Symbols
  & Other Stories, 8
0–9
  1984, 5
A
  ABBA, 7
Z
  Zorn, 2
  Zorn, 9
Å
  Åland, 12
  Åre, 1
Ö
  Öland, 3
Other scripts
  Ωμέγα, 4
--- en
Symbols
  & Other Stories, 8
0–9
  1984, 5
A
  ABBA, 7
  Åland, 12
  Åre, 1
O
  Öland, 3
Z
  Zorn, 2
  Zorn, 9
Other scripts
  Ωμέγα, 4
```

- **The sections come in one order**: symbols, digits, the letters as the language has them, and last
  the words with no heading, which are most often in another script. A section without entries is left
  out; `labels` has every heading of the language.
- **A `Letter` has its heading and its place among them**: a heading may be of several letters, as `CS`
  is in Hungarian, and in Chinese it is the first letter of the reading, or a number of strokes
  (`12劃`), or whatever else the order chosen goes by. `Symbol` is for punctuation, spaces, symbols,
  emoji and empty text, and `Digit` for the digits of every script.
- **Each heading stands once.** Chinese sorts `Adam` far from `阿`, and both are under A: `sections`
  brings them together, which a heading printed wherever the group changes would not.
- **Entries the order holds equal stay as they came**, so entries sorted by page first are listed by page.
- **`group(text)` tells where one text stands.** Groups of one index are ordered as its sections are.
- **`collator` is the order of the entries**, made from the index's own tag and options, so the headings
  and the order agree.

An index takes the [options](#options) a collator does, or their keywords in the tag, and they count
for the headings and the order alike. With punctuation ignored it is passed over at the start of a
text, so `(abacus)` is under A, and with `numeric` the entries under a heading put 9 before 10:

```avin run
import dev.avinlang.collation.{AlphabeticIndex, CollatorOptions, Punctuation}

main()
  val options = CollatorOptions(punctuation = Punctuation.Ignored, numeric = true)
  val words = ["item 10", "(abacus)", "item 9", "axe"]
  for section in AlphabeticIndex("en", options).sections(words) do println(section)
```

```text output
Section(Letter(A, 0), [(abacus), axe])
Section(Letter(I, 8), [item 9, item 10])
```

## Options

`CollatorOptions` (imported from `dev.avinlang.collation`) sets the common ones by name, over what the
language and the tag say. They go with every tag:

| Option | Default | Meaning |
| --- | --- | --- |
| `strength` | the language's, nearly always `Tertiary` | The smallest difference that orders two texts: `Primary` letters alone; `Secondary` then accents; `Tertiary` then case; `Quaternary` then punctuation that was ignored; `Identical` then every code point |
| `punctuation` | the language's, nearly always `Counted` | `Counted` puts spaces and punctuation before digits and letters; `Ignored` passes over them |
| `caseFirst` | the language's, nearly always small letters | `Lower` puts `polish` before `Polish`, and `Upper` after |
| `numeric` | `false` | A run of digits is a number, so `item 9` comes before `item 10` |

```avin run
import dev.avinlang.collation.{Collator, CollatorOptions, Punctuation, Strength}

main()
  val loose = Collator("en", CollatorOptions(Strength.Primary, Punctuation.Ignored, numeric = true))
  println(loose.compare("Co-op", "coöp"))
  println(["step 10", "step-9", "Step 8"] sortBy loose.key)
```

```text output
0
[Step 8, step-9, step 10]
```

Texts that Unicode holds to be the same, such as `Å` in one character or in two, are always equal. Two
others may tie: any that differ less than the strength counts, and a few that differ only in characters
without weight. `Strength.Identical` leaves no such ties, so the order never depends on how the texts
came.

## Threads

A collator may be made on one thread and used on any, by several at once. They take turns at it, so
threads that each have much to sort do better with a collator each. Comparing keys takes no turn.

## Versions and speed

The orders are those of Unicode 18.0.0 and CLDR 49; `collation.unicodeVersion` and
`collation.cldrVersion` are the versions a program was built with.

On an Apple silicon Mac, at `-O2`, sorting 10,000 names of about 12 letters for the first time takes
from 55 to 130 ms by key, depending on the language, and from 300 to 450 ms by `compare`. Making a
collator takes about 1 ms, and about 80 ms for Chinese, whose rules list tens of thousands of
characters. Making an index takes two to three times as long as making a collator, and dividing texts
into sections up to about three times as long as sorting them by key. `avin run bench/sort -O2` measures
it. The package adds 3.6 MB to a program, for the weights of every character and the rules and
headings of every language.

`avin run bench/conformance -O2 -- <files>` checks `compare` and the keys against the
`CollationTest_CLDR_*.txt` files of CLDR's `common/uca`.

## Licence

ISC. The orders are made from data files of Unicode and CLDR, which the unicode package carries under
the Unicode License v3; [LICENSE-UNICODE](LICENSE-UNICODE) is its text, and a program built with this
package holds data under it.
