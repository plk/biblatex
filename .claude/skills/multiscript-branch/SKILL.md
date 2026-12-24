---
name: multiscript-branch
description: Differences between the biblatex multiscript branch (4.0) and master (3.x). Use when merging master into multiscript, porting a fix between them, or changing field, list or name access code on either branch.
---

# biblatex multiscript vs master

`multiscript` is a superset of `master`. Every master feature exists on
multiscript, but most fields, lists and names can also carry a
**multiscript form** (`msform`, e.g. `default`, `transliteration`,
`translation`) and a **multiscript language** (`mslang`, a BCP47 tag such as
`en-us`, `ru-latn`). Internal macros that store or read entry data take these
two extra pieces of information.

## biber pairing: never mix

| | master | multiscript |
|---|---|---|
| biblatex version | 3.x | 4.0 |
| `\blx@bcfversion` / `\blx@bblversion` | 3.11 / 3.3 | 4.0 / 4.0 |
| biber | 2.x (`dev` branch) | biber `multiscript` branch (4.0) |

multiscript **requires the multiscript-enabled biber** (biber repo, branch
`multiscript`, `$BCF_VERSION`/`$BBL_VERSION` 4.0). A 2.x biber can't read a
4.0 `.bcf`, and 4.0 biber writes a `.bbl` that master can't read. To test
multiscript, build and run biber from its `multiscript` branch. Check whether
that branch has the latest `dev` fixes, e.g. the Text::BibTeX 1.00 adaptation,
before blaming biblatex for a problem.

## Internal storage names (the main porting hazard)

Entry data is stored per form and language:

- `\abx@field@<msform>@<mslang>@<field>` for multiscript fields
- `\abx@field@@@<field>` for every other field (empty form and language)
- the same pattern for `abx@list@...` and `abx@name@...`

Multiscript fields are the ones declared with
`\DeclareDatamodelMultiscriptEntryfields` in `blx-dm.def`, tested with
`\blx@imc@ifmsentryfield` (`\ifmsentryfield`). The forms and languages present
for a field are tracked in `abx@fieldmsforms@<field>` and
`abx@fieldmslangs@<field>`.

So master's `\abx@field@langid`, `\abx@field@entrykey`, `\abx@field@labelyear`
and so on do **not exist** on multiscript. There they're
`\abx@field@@@langid`, `\abx@field@@@entrykey`, etc. Code that uses the master
name silently gets an undefined macro: no error, just wrong behaviour.

Known problem on multiscript: it still reads `\abx@field@langidopts` (autolang
code, around the polyglossia `\begin{<lang>}[...]` branch). The `.bbl` reader
stores it as `\abx@field@@@langidopts`, so `langidopts` is ignored. It should
use the `@@@` form.

## User-level and internal command signatures

- Data accessors take `[<msform>][<mslang>]` before the field name, defaulting
  to `\blx@msform` and `\blx@lmslang`, and are defined with
  `\DeclareDocumentCommand` / `\DeclareExpandableDocumentCommand` (xparse
  `O{\blx@msform} O{\blx@lmslang} m`), not `\newrobustcmd`. Examples:
  `\thefield`, `\strfield`, `\usefield`, `\iffieldundef`, `\iffieldequals`,
  `\iffieldequalstr`, `\iffieldsequal`, `\iffieldint`, `\iffieldnum`,
  `\iffieldbibstring`, `\iffieldxref`, `\iflistundef`, `\ifnameundef`,
  `\thelist`, `\thename`, `\restorefield`, `\savefield`, ...
- `\printfield` is `[<format>][<msform>][<mslang>]{<field>}` (also
  `\printlist`, `\printnames`).
- Data annotation macros (`\if*annotation`, `\has*annotation`,
  `\get*annotation`) take `[<msform>][<mslang>]` as optional arguments 1 and 2,
  so `\getitemannotation[somefield]` becomes
  `\getitemannotation[][][somefield]`.
- Name and list formats contain `name:langswitchon`/`name:langswitchoff` and
  `list:langswitchon`/`list:langswitchoff` (the "on" macro after
  `name:delim`/`list:delim`, the "off" macro at the end) for per-item language
  switching.
- Name-list hashes include form and language:
  `<namelist><msform><mslang>namehash`, `...bibnamehash`, `...fullhash`,
  e.g. `\strng{authordefaulten-usnamehash}`.

When porting a master fix that defines or changes one of these, keep the extra
optional arguments and pass them on.

## Options and language scopes

- Package option `msform` (default `default`); `refcontext` keys `msform` and
  `mslang`; name option `mslang`.
- `mslang` scopes: `\blx@gmslang` (global, written to the `.bcf`),
  `\blx@mslang` (current refcontext), `\blx@lmslang` (BCP47 tag of the entry's
  `langid` if set, otherwise `\blx@mslang`), `\blx@nmslang` (an individual
  name's `mslang` annotation).

## .bbl format

multiscript biber writes optional form and language arguments:
`\name[<form>][<lang>]{...}`, `\list[<form>][<lang>]{...}`, `\field...`, plus
`\namepartms`, `\listitemms` and `\fieldmssource`. The reader maps these to
`\blx@bbl@msdef` (`\blx@bbl@msfielddef`, `\blx@bbl@msnamedef`,
`\blx@bbl@mslistdef`) and `\blx@bbl@fielddef{<msform>}{<mslang>}{<field>}{<value>}`.
Internal calls for non-multiscript fields pass empty first arguments:
`\blx@bbl@fielddef{}{}{labelnumber}{0}`.

## Merging master into multiscript: checklist

1. Version conflicts in `biblatex.sty`, `biblatex.tex` (`revision=`),
   `biblatex.bst` (`$Revision$`): keep multiscript's 4.0.
2. Release notes (`CHANGES.md`, the `release` list in `biblatex.tex`): keep the
   4.0 entry first and add master's new 3.x entries below it.
3. Code conflicts: take master's logic, then translate every field, list and
   name macro to the multiscript storage name and keep multiscript's extra
   arguments.
4. **Check the code that merged cleanly as well.** Master code outside conflict
   markers can still use old names. After the merge:
   `grep -n 'abx@\(field\|list\|name\)@[A-Za-z]' tex/latex/biblatex/*.sty tex/latex/biblatex/*.def`
   and convert each hit to `@@@` (or the `@<msform>@<mslang>@` form for
   multiscript fields).
5. Example PDFs in `doc/latex/biblatex/examples/` conflict as binaries:
   regenerate them after the merge rather than picking a side.
6. Test with the multiscript biber, never with biber 2.x.
