# six.mics.dev catalogue (`data/community-sixmics/`)

`catalogue.tsv` is the asset catalogue published by [six.mics.dev](https://six.mics.dev), a third-party GTA VI asset
browser, normalised to one row per hash. It is kept here because it carries category data the community index has no
column for (section, category, sub-category, a human-readable label, the archive a model lives in). Credit for the
whole catalogue goes to six.mics.dev.

The site publishes no license, so the MIT license of this repository does not cover what comes from it. Only the
hashes, names and the category columns below are used. If you run six.mics.dev and want this taken out or credited
differently, open an issue.

## How the names relate to the MIT index

Of the 38,009 rows, 35,971 have a `name` that joaat-hashes to the row's hash (lower-case joaat). Those are
hash-verified names exactly like every other source in `data/community/`, so they are merged into the MIT index there
with the source tag `six.mics.dev`, alongside whatever names that hash already had. six.mics.dev was never allowed to
overwrite or replace a name already in the index: 35,879 of those hashes were already named (six.mics.dev is recorded
only as an extra source on them) and 92 were previously unnamed (added by six.mics.dev). A six.mics.dev name is a
sourced, hash-verified community label, no stronger than any other `named`-level entry; it is never treated as
confirmed, and the confirmed and likely names in `data/save/` are untouched.

The remaining 2,038 rows are not verified names and are not in the MIT index: 2,037 carry a placeholder id of the
form `<hash>_0` (the site had no name for the asset, only a category and a label such as "Street ped . man"), and 1
(`eb4fe6f6`, `inflatabletowring`) is a proposed name that does not hash to its hash. They live only in this catalogue,
for their category data.

## Columns

| Column | What |
|---|---|
| `hash_hex` | the 32-bit hash, `0x` + 8 hex digits |
| `hash_signed` | the same hash as a signed 32-bit integer, as the site shows it |
| `name` | the asset name or the site's placeholder id; a `named`-level, unverified community label |
| `pretty_name` | the site's human-readable label, where it has one |
| `section` | props, characters, clothes, weapons or vehicles |
| `category_label`, `sub` | the site's category and sub-category |
| `body` | extra detail where the site has it |
| `archive` | the archive the asset is read from, for example `levels.rpf` or `packs.rpf` |
| `source` | always `six.mics.dev` |

Everything in this folder is MIT-indexed data about a no-license source; see `third_party/LICENSES.md` for the credit
note alongside the repository's other sources.
