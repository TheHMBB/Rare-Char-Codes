# Rare Hanzi Code Table (Wubi 86 / Pinyin)

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | English

Only **rare characters that mainstream input methods cannot type or look up**:
for each character, its Wubi 86 code, pinyin reading, and Unicode code point,
with missing items left empty and stated as such. Looking up the code of such a
character online means searching websites one character at a time; no offline
dataset exists. This table collects them in one place for input-method authors,
lookup tools, and Wubi learners.

**Why no common characters**: common characters are supported by virtually every
input method and their codes are documented everywhere; re-hosting them adds
nothing. This repository covers only the increment — characters mainstream code
tables are missing a code or a reading for.

This repository contains **factual code data only** — no definitions.

## Inclusion criteria

Baseline "mainstream code tables": the Jidian Wubi merged table (70,984 single
characters before this supplement) and the `pinyin_simp` reverse-lookup table
(44,452 single characters). Three categories are included, plus 2 corrections:

1. **No Wubi code before, supplemented here**: 2,572 characters
   (215 via zdic.net lookup, 2,357 from lxgw/wubi86-super)
2. **Still no Wubi code**: 405 characters (pinyin known, code column empty;
   mostly Extension H, compatibility supplement, and private-use characters)
3. **Wubi code but no pinyin reading**: 28,969 characters (pinyin column empty;
   mostly Extension B ancient characters with no Mandarin reading data). 340 of them
   (Extension A and basic block) had pinyin readings supplemented on 2026-12-30, plus 200 Extension B characters on 2026-12-31
   via zdic.net lookup; their `source` column reads "极点合并表（拼音：汉典查询）"
4. **Code corrections**: 𰻝 and 𰻞, corrected from the erroneous code `pwya`
   to `pwyp` after verification on zdic.net

## Coverage (2026-12-31)

| Item | Count |
| --- | --- |
| Characters total | 32,488 |
| With Wubi 86 code | 32,083 |
| With pinyin reading | 3,519 |
| With both | 3,114 |
| Wubi only, no pinyin | 28,969 |
| Pinyin only, no Wubi code | 405 |

## File format

### `data/char_codes.tsv`

Tab-separated, UTF-8, with a header row:

| Column | Description |
| --- | --- |
| `char` | The character (single Hanzi) |
| `wubi86` | Wubi 86 code; multiple codes comma-separated; empty if none |
| `pinyin` | Pinyin reading (no tone marks); multiple readings comma-separated; empty if none |
| `unicode` | Unicode code point, e.g. `U+30EDD` |
| `source` | Source of the Wubi code, per row (see below) |

### `data/missing_codes.tsv`

Characters still missing a code, for future completion: the `type` column separates
"无五笔码" (no Wubi code, 405) from "无拼音" (no pinyin, 28,969).

## Sources and licensing notes

The `source` column records where each Wubi code came from:

- **极点合并表 (Jidian merged table)**: category 3 characters (Wubi code, no pinyin)
  take their codes from the merged Jidian Wubi (KyleBing/rime-wubi86-jidian) and
  rime-wubi86 table; they are included because their pinyin reading is missing.
  The licensing status of Jidian Wubi is unclear and is stated as such here;
  rights holders are welcome to open an issue.
- **汉典查询 (zdic.net lookup)**: 215 characters whose codes were looked up individually
  on zdic.net on 2026-12-29/30; factual data.
- **lxgw/wubi86-super**: 2,357 characters taken from that open large-charset code table.
  That repository ships no LICENSE file, so its licensing status is unclear; this is
  stated plainly here with thanks. The author is welcome to open an issue.
- **汉典核对修正 (zdic-verified correction)**: 𰻝 and 𰻞, corrected from the erroneous
  code `pwya` to `pwyp` after verification on zdic.net.
- **无五笔码 (no Wubi code yet)**: 405 characters awaiting a code source.

Pinyin readings come from the Unihan database and mozillazg/pinyin-data (MIT licensed,
notice retained), exported via the reverse-lookup dictionary built from Rime Frost's
large character table and related sources. The 340 Extension A / basic-block readings
supplemented on 2026-12-30 come from per-character zdic.net lookups (factual data),
marked row by row in the `source` column.

This repository's data is licensed under **CC BY 4.0** (see LICENSE); please
attribute the source when using it. Upstream parts with unclear licensing
(Jidian Wubi, lxgw/wubi86-super) are noted above; evaluate them yourself.

## Corrections

Found a wrong code, or want to fill in a missing one? Issues and pull requests are
welcome — please include the character, code point, and your basis (decomposition
reasoning or source).

## Related projects

- [TheHMBB/Wubi-Dictionary](https://github.com/TheHMBB/Wubi-Dictionary): Wubi phrase supplement table (this repo is rare single-character codes; maintained separately)
- [TheHMBB/trime](https://github.com/TheHMBB/trime): Trime input method fork shipping the Wubi table this data comes from
