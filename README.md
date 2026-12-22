# GTA 6 hash database (GTA VI joaat names)

Grand Theft Auto VI (GTA 6) stores names as 32-bit joaat hashes: stats, items, vehicles, missions, save keys, radio
songs. This repository is a lookup table for them. It covers what each hash in a GTA VI story save stands for, how the
name was found and how sure it is, and one merged index of 1.73 million hashes from the game files, Save Garage and the
community's GTA 6 name lists.
Everything is plain tab-separated text, sorted, one row per hash, so it works with any tool: grep, a spreadsheet,
Python or a modding tool.

## Latest update (7 December 2026)

- **6,723 new hashes: the community index is now 1,731,544 hashes.**
- **Vehicle mod names from the game files (6,445 names):** 5,043 mod items (`vehiclemod_<part>`), each checked twice
  against the game's item catalogue: the item's hash and the hash of the part it fits. Also 1,396 mod slots
  (`slotid_vmod_<model>_base_<suffix>`) and 6 part names. 936,064 hashes now carry the `game-files` source.
- **280 names from Save Garage 1.54.0:**
  - 47 costume pieces other characters wear;
  - the 119 words of the phone app's car names (`VEH_NAME_n`, `VEH_LAST_NAME_n`);
  - 33 unlocks (races, race challenges, drone race payments, arcade games, a cheat);
  - police and standout presets, the Marksman rifle's kit and parts, vehicle weapons and trackers;
  - map categories, clothing wear states and social media accounts.
- **Save tables:** `items.tsv` gains the 47 costume pieces and names 18 more vehicle mod items (5,815 of 6,063 named).
  `json_keys.tsv` names `NameOptions1` and `NameOptions2`, the columns of a car's phone app name (615 of 843).

Use it to read GTA 6 save files, name hashes in game data, or check a name before you use it. The save tables come
from [Save Garage](https://github.com/NotHGM/save-garage), a GTA VI story save editor for PS5, where every name was
checked against real saves.

## What's inside

### `data/save/`: the story save, decoded

Every hash that appears in a PS5 story save, named or not, with the evidence for each name.

| File | What it holds | Named |
|---|---|---|
| `stat_bases.tsv` | Stat names, the first part of a stat key such as `lifetimemoneyearned` | 342 of 386 |
| `stat_qualifiers.tsv` | Stat qualifiers: weapons, vehicles, places, activities, game modes | 2,546 of 3,763 (another 1,191 have the game's label, 23 a description) |
| `stat_owners.tsv` | Stat owners: the total, Lucia, Jason, missions, gang operations, arcade games | 235 of 239 |
| `items.tsv`, `slots.tsv` | Inventory item and slot IDs, including wardrobe, hair, tattoo, nail and outfit-kit items | 5,815 of 6,063 (another 122 have a meaning; 5,480 have the game's name for the item) and 554 of 586 |
| `sections.tsv`, `json_keys.tsv` | The save's own sections and JSON keys (hashed as written, not lower-cased) | 65 of 82 and 615 of 843 |
| `stat_screen_labels.tsv` | Whole stat rows and what the game's stats screens call them | 393 rows |
| `text_ids.tsv` | IDs that are the key of their own on-screen text (discovery entries, radio stations, text messages, unlockables), and the clothing shops' style and colour labels (`clothing_style_NNNN`, `clothing_color_variant_NNNN`); the 158 vehicle names and the 3,348 shop labels also carry the name that hashes to them | 4,041 |
| `suffix_text_ids.tsv` | Social media posts, news articles and accounts, whose text is keyed by the ID's name plus `_caption`, `_header` or `_handle` | 2,360 |
| `collectibles.tsv` | Keys of the collectible tables: hoops, street art, doubloons, flamingos, magazines, books, watches, magazine styles, cards | 1,012 |
| `vehicle_compendium.tsv` | Every base-model vehicle: model, the key the compendium uses (the hash of its game name), the page that counts it | 231 |
| `gang_operations.tsv` | The 44 gang locations: owner hash, gang, the name the map uses, and whether it counts for 100% | 44 |
| `missions_and_tasks.tsv` | Content IDs of story missions, optional tasks and side missions, with titles | 137 |
| `robbery_locations.tsv` | Robbery locations by type | 175 |

The columns that matter most:

- `confidence`:
  - **confirmed**: two independent proofs, such as a literal from a dump that also fits where it sits in the save, or a second hash.
  - **likely**: one structural fit from a search whose chance rate was measured with decoy hashes and found near zero.
  - **named**: from the earliest lists, before grades were kept, or from Save Garage's own item data, which keeps no grade.
  - **inferred**: a label taken from the game's own stats screens.
- `game_label`: the game's own text for the value, where its text table has one.
- `meaning`: for a hash whose real name is still unknown, what the value holds, worked out from how it behaves across many saves.
  In `items.tsv` it is Save Garage's description of an outfit piece or one of Lucia's story hair kits: a description, not a name.
- `source`, `evidence`, `research_round`: how the name was found.

### `data/community/`: every known name, merged by hash

`hashes_0.tsv` to `hashes_f.tsv`, split by the first hex digit of the hash: 1,732,552 hashes with every name proposed
for them and where each came from. It merges:

- `game-files`: archive entry names read from the game files (Xbox Series 1.0.2.1) by our own runs, or found by our own
  brute force over them, each checked by MurmurHash3 (name64) against the archive's table of contents, plus the
  game's vehicle model names, and the vehicle mod item and slot names checked by joaat against the game's item
  catalogue (936,064 hashes);
- `save-garage`: the names verified above, every name Save Garage 1.51.0 resolves a save value to, and every name
  Save Garage 1.54.0 holds next to its hash (joaat checked; names it calls weak, unconfirmed or rejected left out);
- `twistit`: 634 names from TwistIt's research, credited to someasshole, each checked by joaat;
- the public GTA VI name lists: asm512, lynxnathan, tarekmania, ahmed605's strings database as of 25 November 2026
  and its later names that OpenVI-CE doesn't have (`ahmed605`), openrage's settings save field names, parser names and
  the script and archive names OpenVI-CE doesn't have (`openrage`), Vice Viewer VI's own names from the game's
  executables and decoded entries, with each name's stem (`viceviewervi`), the RPF9 asset paths HolyRoses's
  gta6-explorer recovered (`gta6explorer`) and two names from 0x000NULL's vicerpf (`vicerpf`);
- the radio track categories and DJ speech categories of CherryXIV's GTA VI Radio Simulator (`radiosim`), the text
  label names recovered in psviethoa's gta6-text-lang (`gta6-text-lang`, dumped by CyberLeek), the names in DurtyFree's
  GTA VI data dumps (`durtyfree`, with its 210,645 model names) and in Zia-ullah-khan's car spawn maps
  (`zia-ullah-khan`), and the hash-verified names from six.mics.dev's asset catalogue (`six.mics.dev`, 35,971 names,
  92 of them on hashes the index had not named before; its full catalogue is in `data/community-sixmics/`).

A hash can have several names. When one of them comes from `save-garage`, that name has been checked against real
saves; one from `game-files` is in the game's own files.

**Provenance.** The names come from hash-verified sources we may publish. OpenVI-CE's GTA6-StringsDatabase reserves
all rights, so out of respect for its licence the index no longer carries its names, nor those of lists derived from it
(Vice Viewer VI's "Xbox file list (OpenVI-CE)" rows, ahmed605's list after 25 November, openrage's vocabulary,
RPFPackLib), unless a clean source (the game files, Save Garage, an independent list) names them too. The 6 December
2026 update removed 708,600 hashes (and 280 more names from hashes that stay), kept 797,312 hashes those lists had
named under the clean source that confirms them, and added 1,071 new hashes (634 from TwistIt, 434 from Save Garage
1.51.0, 3 from gta6-explorer).

### `data/natives/`: script natives

`natives.tsv`: 6,831 script natives by their 64-bit hash (these aren't joaat names, so they have a table of their
own), 4,722 of them named, with the namespace, the names proposed and where they came from, and from
OnlyMoisties' table the PS5 handler, parameters and return type. Sources: OnlyMoisties/gta6-native-db (PS5
01.002.001, `onlymoisties`) openrage's natives-gta6-merged.json (Xbox 1.0.2.1, `openrage`) and RAGEngineer's GTAVI-Native-Database
(`ragengineer`).

### `data/community-gpl/`: names from GPL-3.0 sources

`hashes.tsv`: 28,955 hashes named by SixNG, Two-Play/openRAGE, tarekmania's confirmed layer (which uses SixNG),
Neon Tide's vehicle preset ids and VIper's timecycle names. Their GPL licences don't allow them in the MIT index, so
this folder is GPL-3.0 (see its `README.md` and `LICENSE`); 1,724 of the hashes aren't in the MIT index.

### `data/community-sixmics/`: the six.mics.dev catalogue

`catalogue.tsv`: the 38,009-row asset catalogue from [six.mics.dev](https://six.mics.dev) (props, characters,
clothes, weapons and vehicles), kept for the category data the community index has no column for (section, category,
label, the archive each asset lives in). Its 35,971 hash-verified names are merged into the MIT index above as
`six.mics.dev`; the 2,038 rows with a placeholder id or a name that does not hash to its hash live only here. See its
`README.md`.

### `data/game/`: game data tables

`game_data.tsv` lists 4,743 hashes from the game's metadata tables, as dumped by DurtyFree: peds, vehicles, weapons,
ammo, pickups, animal tunings, ped capsules and navigation, doors, vehicle colours and plates, weapon accuracies and
damage modifiers. A name is given only when it hashes to the row's hash (887 rows). The other 3,856 hashes are still
unnamed: `other_names` shows any name the community index proposes for them (760 rows).

`vehicles.tsv` lists the game's 324 vehicle models, read from the game files: model hash, model name (joaat checked),
and the game's English display name and make (294 have one).

### `data/traffic/`: traffic and car spawns

Which kinds of vehicle the game spawns where, from Zia-ullah-khan's car spawn maps (read from the game's popcycle table
and zone volumes):

| File | What it holds |
|---|---|
| `areas.tsv` | 199 named areas with their hash, position, size and the traffic schedule they use |
| `schedules.tsv` | 137 traffic schedules: the weight of each vehicle category in each of the 12 time slots |
| `zones.tsv` | 200 zone volumes: schedule, source file, centroid, height and outline |

Most schedule hashes are still unnamed. If you find one, a contribution is welcome.

### `data/radio/`: the radio

| File | What it holds |
|---|---|
| `stations.tsv` | The 29 stations, with their keys |
| `song_names.tsv` | 1,681 song and recording names with their 32-bit and 29-bit hashes (audio uses both) |
| `tracklist.tsv` | The published track list by station |

`data/counts.json` has the size of every table.

## Looking things up

`tools/lookup.py` needs only Python 3:

```
python3 tools/lookup.py 0x5299e475           # a hash: every table that knows it
python3 tools/lookup.py lifetimemoneyearned  # a name: its hashes and where they appear
python3 tools/lookup.py --search robbery     # names, labels and titles containing a word
python3 tools/lookup.py --hash "Some Name"   # the joaat hashes of a string
```

Most names are hashed in lower case. The save's JSON keys and sections are hashed exactly as written, so the tool
prints both forms.

## How the save names were found

- **Name lists:** candidate names from the community lists, game text and dumps of other RAGE games were hashed and
  matched against the hashes in real saves.
- **Brute force:** word combinations and numbered families were searched. The last step of joaat can be undone, so a
  name's suffix can be added to a hash without knowing the name.
- **Decoys:** every search was also run against random hashes. A name is only kept when real hits clearly beat the
  decoy hits.
- **Game files:** archive entry names read from the game's files, and names found by brute force over them, are kept
  only when their MurmurHash3 matches the archive's table of contents. A vehicle mod item's name is kept only when its
  joaat is the item's hash and the joaat of its part name is the part the game's item catalogue gives for that item.
  A mod slot's name is kept only when its joaat is a slot the catalogue lists (the same search found no decoy hit).
- **Behaviour:** names and meanings were checked against how each value changes across 20 saves of two playthroughs,
  and against the game's own stats screens on a PS5.

## Contributing

Found a new name or a wrong one? Add it to a file in `contributions/` and open a pull request; `tools/check_contribution.py` checks every hash against its name first. [CONTRIBUTING.md](CONTRIBUTING.md) explains the format, and the **New names** and **Wrong name** issue forms work too if you'd rather not open a pull request.

## Related

- [Save Garage](https://github.com/NotHGM/save-garage): edit a GTA VI story save on PS5 (money, ammo and guns, stats,
  levels, 100% completion, the story cheats and every value in the save), built on these names. Website:
  [savegarage.dev](https://savegarage.dev).

## Sponsoring and citing

- **Sponsor:** the database is free. If it helps your project, you can support the work through
  [GitHub Sponsors](https://github.com/sponsors/NotHGM).
- **Citing:** if you use these names in your work, cite the database from [CITATION.cff](CITATION.cff) (GitHub's
  "Cite this repository" button gives APA and BibTeX), and credit the sources it merges, listed in
  [third_party/LICENSES.md](third_party/LICENSES.md).

## License

MIT (`LICENSE`) for this repository's own work. The asm512, lynxnathan, tarekmania, ahmed605, openrage, Vice Viewer
VI, GTA VI Radio Simulator, gta6-explorer and vicerpf name lists and the radio catalog are MIT licensed too; their license texts are in `third_party/LICENSES.md`.

DurtyFree's GTA VI data dumps, Zia-ullah-khan's car spawn maps, Cuebert's gta6-save-editor (three save field names),
OnlyMoisties' native table, psviethoa's gta6-text-lang (text label names) and six.mics.dev's asset catalogue (names
and categories, in `data/community/` and `data/community-sixmics/`) are published without a license. Only their names,
hashes and tables are used here, each marked with its source, and
the MIT license here does not cover them. If you wrote one of them and want it taken out or credited differently, open
an issue.

No names from OpenVI-CE's GTA6-StringsDatabase (all rights reserved) are published here on its authority: see
**Provenance** above.

`data/community-gpl/` is GPL-3.0 (its own `LICENSE`), for the names from SixNG, Two-Play/openRAGE, tarekmania's
confirmed layer, Neon Tide and VIper.
