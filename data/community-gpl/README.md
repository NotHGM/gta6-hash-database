# GPL-3.0 names (`data/community-gpl/`)

Names from sources published under the GNU General Public License v3.0. The GPL doesn't allow them in the MIT index
in `data/community/`, so they are kept here, under GPL-3.0 (`LICENSE` in this folder). Everything else in this
repository stays MIT.

`hashes.tsv` lists each hash with every name these sources propose for it, where each came from, and `in_mit_index`
(`yes` when the MIT index has the hash too, with names of its own).

| Source | What | How it is hashed |
|---|---|---|
| [holdmysocks/SixNG](https://github.com/holdmysocks/SixNG) (`sixng`, commit 67fc274) | `crates/sixng-core/src/names_exe.txt`: meta field and struct names from the game executable's parser table; `crates/sixng-core/src/enum_values.txt`: enum value names | joaat of the name as written |
| [Two-Play/openRAGE](https://github.com/Two-Play/openRAGE) (`two-play-openrage`, commit 36395ab) | `crates/rage-formats/src/meta_names.txt`: metadata field and type names (its header says they come from CodeWalker's MetaNames) | a bare name hashes as written; `name hash` lines give the hash |
| [tarekmania/gta6-namehash](https://github.com/tarekmania/gta6-namehash) (`tarekmania-confirmed`, commit 92fae94) | `confirmed.json`, its confirmed layer from 28 November 2026 (with SixNG's enum value names since that commit), which it builds partly from SixNG | the hash it gives |
| [NeonTideVI/neon-tide](https://github.com/NeonTideVI/neon-tide) (`neon-tide`, commit ca22e28b, GPL-3.0-or-later) | `neon-save-editor/src/presets.rs`: 279 vehicle preset ids (special versions), which Neon Tide takes from the [SixStarMods vehicle list](https://sixstarmods.com/wiki/vehicles/), read from the game files; four of them are in our own saves. Plus `lowline_police` from `vehicles.rs`, in our saves too. Ids only, not their display names | joaat of the id as written |
| [viper-community/viper](https://github.com/viper-community/viper) (`viper`, commit 4d25e17, GPL-3.0-or-later) | `.agents/skills/viper-modding/references/timecycle-variables.md`: 50 names, its timecycle variable names (the XML tags), two modifier names and the two timecycle XML root elements, which it checked against GTA VI 1.0.2.1's `common.rpf`. Names only | joaat of the lower-case name |

Credit for each name goes to its source, and the GPL-3.0 terms of those sources apply to this folder. If you wrote one
of them and want it taken out or credited differently, open an issue.
