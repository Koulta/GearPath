# GearPath dev kit

Koulta's WoW: Forever gear addon. This folder is the durable copy: the addon's
source, the offline test harness, the CurseForge kit, and these notes. The
game loads the copy in `<flavor>\Interface\AddOns\GearPath`, not this one.

## Tracker

Koulta's GearPath Tracker (to-dos, scheduled check-ins, in-game checks, plans, done, key facts):
https://claude.ai/artifact/22SminAgDNTEXrtFiM1dbK (pinned in his claude.ai sidebar). Its rows are
the `items` collection of the page's database: fields section (you, scheduled, ingame, later,
done, facts), title, detail, owner (You, Claude, Scheduled), when, done, order. At the end of
every GearPath session, update it with the ArtifactData tool on that URL: tick what got done,
add what was decided, move finished work to `done`. Never delete Koulta's own rows.

## Permissions

- **QuestieDB data as a built-in backup: allowed.** TheCrux (BreakBB, Questie lead, a GPL-3
  signer) replied on Discord, October 30, 2026: using the data "as backup" for people who don't
  have Questie installed "sounds good, yes", as long as GearPath tries the real QuestieDB first.
  Screenshot: `permissions/questie-thecrux-2026-10-30.png`. Credit Questie and QuestieDB; no
  Questie name or logo in GearPath's branding.
- He also said QuestieDB will soon be released on CurseForge as a standalone library. When it
  is, make QuestieDB (not Questie) GearPath's Required dependency on CurseForge, and list it in
  the TOC's OptionalDeps as now (`QuestieDB`).

## Folders

- `addon/` – the newest version, released or not (CHANGELOG.md says which; copy it into `Interface\AddOns\GearPath`).
  Bindings.xml sits next to the TOC; the game loads it by itself.
- `harness/` – offline tests: a fake WoW client (`wow.lua`), fake character,
  items and QuestieDB (`data.lua`), fake DaylightUI (`dui.lua`), the tests (`run.lua`),
  every language's Equip lines (`locales_test.lua`), GearPath's own text in every
  language (`text_test.lua`), the upgrade math (`scoring_test.lua`), QuestieDB's
  zone data breaking every way (`zone_test.lua`) and the real-QuestieDB loader (`qdb.lua`).
- `queries/` – one-off scripts (`weights.lua` ranks equal-budget stats per class;
  `speed.lua` times the full scan on the real QuestieDB; `sweep.lua` checks every
  pick as one class, faction and level against the real QuestieDB; `zones.lua` checks
  QuestieDB's zone and dungeon tables after a QuestieDB update).
- `curseforge/` – release zips, description, logo. Listed as "GearPath Forever"
  (the name "GearPath" is taken there).

## Running the tests

Needs Lua 5.1. From `harness/`, nine runs; all must end with 0 failed and 0 errors:

    lua5.1 run.lua <addon folder> native
    lua5.1 run.lua <addon folder> native nodb
    lua5.1 run.lua <addon folder> native nojournal
    lua5.1 run.lua <addon folder> daylight
    lua5.1 run.lua <addon folder> daylight nodb
    lua5.1 run.lua <addon folder> daylight nojournal
    lua5.1 run.lua <addon folder> ellesmere
    lua5.1 run.lua <addon folder> ellesmere nodb
    lua5.1 run.lua <addon folder> ellesmere nojournal

(`ellesmere` loads `eui.lua`, a stand-in for EllesmereUI written from its published
SKINNING_API.md: it records which frames GearPath hands it, and fakes its bag icon hook.)

Every class (and Alliance): `lua5.1 classes.lua <addon folder> <CLASS> [Alliance]` for
WARRIOR PALADIN HUNTER ROGUE PRIEST SHAMAN MAGE WARLOCK DRUID; each must end
with 0 failed and 0 errors (what the class can wear, dual wield, two-handers,
relics, the ranged slot, the stat order, faction rules).

Weights check: `lua5.1 queries/weights.lua <addon folder>` should say
"all orders match the guides".

Upgrade math: `lua5.1 scoring_test.lua <addon folder>` and zone data:
`lua5.1 zone_test.lua <addon folder>`; both must end with 0 failed and 0 errors.
October 23, 2026 (0.7.1 work): every suite above, 3,192 checks, 0 failed.
October 29, 2026 (0.7.2): every suite above, 0 failed.
November 7, 2026 (0.7.14): every suite above, 0 failed (native 459 checks).
November 9, 2026 (0.7.16): every suite above, 0 failed (native 499 checks).

QuestieDB zone check after a QuestieDB update: from `harness/`,
`GPDIR=<addon folder> lua5.1 qdb.lua <QuestieDB folder> ../queries/zones.lua` (shape only;
the game's map names are only there in game: `/gp zones` does the full check).

Translations: `lua5.1 text_test.lua <addon folder>` must end with 0 failed: every
string the code passes through `L[...]` has all eight translations, format codes
match the English, and the addon runs in each language. A new UI string needs a
`t(...)` line in Data/Text.lua (English, de, fr, es, pt, ru, ko, zhCN, zhTW).

Speed: `GPDIR=<addon folder> LEVEL=30 lua5.1 qdb.lua <QuestieDB folder> ../queries/speed.lua`.
October 2026 (beta data, 21,279 items): load 30-40 ms; first scan 0.14-0.47 s of work
spread over about 1.1-1.4 s; rescan about 0.1 s; memory 4.7-6 MB. In game, `/gp status`
gives the real numbers (`/gp report` too).

Class sweep (real data): from `harness/`,
`GPDIR=<addon folder> CLASS=WARRIOR FACTION=Horde LEVEL=30 [SPEC=arms] [VERBOSE=1] lua5.1 qdb.lua <QuestieDB folder> ../queries/sweep.lua`.
It checks each pick against its own table of what each class can use (Forever's
changes included), the slot rules (off-hand weapons only with Dual Wield, shields,
relics, two-handers), your faction's vendors and no item picked twice; since 0.7.6 also faction rules checked on their own (no quest only the other faction gives or whose race list leaves you out, no drop from your own faction's people, nothing Best now in the other faction's home zones by area id, neutral givers and vendors excepted). Also nothing Best now in a zone 10+ levels above you (by area id). November 5, 2026 (0.7.6), QuestieDB 1.0.10: 162 runs (both factions, levels 5/8/10/15/20/30/40/50/60), 0 problems. November 6, 2026 (0.7.7), QuestieDB 1.0.11 and ForeverDungeonJournal 1.7.0: 210 runs (108 + every non-default spec at 20/40/60, both factions), 0 problems; zones OK (129 dungeons, 129 entrances); speed 80 ms rescan, 5.1 MB. November 7, 2026 (0.7.10): 210 runs again, 0 problems. Run it for
all nine classes, both factions, levels 10/20/30/40/50/60 (108 runs) plus each
non-default spec; every run must say 0 problems. October 23, 2026: 0 problems.
October 29, 2026, on QuestieDB 1.0.9 (the live client's): 204 runs (108 + every non-default
spec at 20/40/60, both factions), 0 problems. The live QuestieDB is in
`C:\World of Warcraft\_forever_\Interface\AddOns\QuestieDB`; four stub files under
`src\corrections\Forever\legacy` sit too deep for the bridge to copy (8 folders): the
`src\corrections\Era` stubs of the same names stand in for them offline (both are
stripped stubs; the data is in the TOC).

## Deploying to the game

1. Look at the installed copy first: if a file there is newer than the last
   deploy, Koulta edited it; adopt the change, don't overwrite it.
2. Copy only changed files; check the sizes afterwards.
3. A NEW file listed in the TOC only loads after a full game restart, not /reload.
4. In game: never turn on "Allow custom scripts" or change security settings.
   Check through GearPath's own window and commands.

## Rules for the work

- Testing in game with computer use: never "open" Wow.exe to focus it (that starts a second
  copy of the game at the login screen). Click inside the game window instead. (Nov 13)

- Use DaylightUI's public API only; copy none of its code or art.
- Don't copy GearQuest's data (All Rights Reserved).
- QuestieDB and ForeverDungeonJournal are read live, never copied.
- Plain, consistent wording in both looks (native and DaylightUI).
- GearPath is MIT (`addon/LICENSE`, also to be copied to the repo root for GitHub). Checked
  October 23: no Questie/QuestieDB code or data anywhere (addon, harness, queries, release zips).
- QuestieDB's zone tables are internal (`ZoneDB.private`): only ZoneData.lua reads them,
  checked, with the game's own maps and the Dungeon Journal behind them.

## Stat weights (Data/Classes.lua)

October 29, 2026: every spec checked against Sharpie's Gear Judge 3.2.7 (Forever, MIT,
wowsims-based): its level-60 profile and its level-30 leveling curve. Hit, crit and main stats
agreed within 2x. Where both disagreed with GearPath by more than 2x, GearPath took Gear Judge's
leveling value (or, where Gear Judge's two disagree with each other, the one nearer ours), unless
that would break a guide order (Affliction and Feral Spirit kept). Eleven values changed; the
list is in CHANGELOG.md (0.7.2).

November 6, 2026 (0.7.7): rechecked against Gear Judge 3.2.11 (its leveling weights rebuilt on
Blizzard's launch notes, 3.2.8 to 3.2.11), by the same rule: both its leveling curve (levels
20, 30 and 40) and its level-60 profile more than 2x off. Four flags: Affliction Mp5 1.2 -> 0.6
and Demonology Intellect 0.6 -> 0.29 changed; Affliction Intellect and Feral Spirit kept for the
guides' order. Note: its leveling rows price hit and crit far lower than its level-60 profiles
(1% hit about 1.4 spell power at level 30), so hit and crit only count as off when both are.
The comparison reads its Curves and Classes files as text (Python regex), never runs them.

Dual-wield hit (0.7.8, Nov 6): Classes.DW_HIT_CAP = 24 (method.gg's Forever hit guide) and
DW_HIT_SHARE = 0.6 (Gear Judge 3.2.11's ApplyForeverHitKnees for DW Fury, rogues and melee
hunters: full to 5%, 60% to 24%, 5% past; GearPath uses 0 past 24% as it does past every cap).
Score.DualWielding(): a one-hand or off-hand weapon in the off hand right now.


Since 0.7.0 each class has specs (`Classes.SPECS`; tanks and healers too). The
table below is each class's first spec, the default; the other specs override
weights, weapon speed (`speed = { base, k }` per hand) and main-hand type
(`mainType`). A player's own edits are kept per spec (`GP.char.specWeights`).
Racials aren't scored (since 0.7.1): Forever's Oct 15 beta notes made them flat bonuses
with any weapon (Human Ruthless +2% crit, Orc Savage +1% crit, Dwarf Earth Fury +2% crit damage).
Weapon DPS = 14 x the attack power weight (Forever: 14 AP = 1 DPS), off hand half (Combat
4.4 with Dual Wield Specialization); hunters' ranged DPS = 14 x ranged AP. Hit past
`Classes.HIT_CAP` (beta: 5% attacks, 4% spells vs your level; not official) counts for nothing.
"Damage and healing" spell power also counts as Healing. Agility follows the guides' order
(Koulta's call, Oct 23): Forever hasn't published its Agility-to-crit ratios.
The ORDER of stats comes from
Forever's guides (wow.gg spec guides; Warcraft Tavern class and stats guides;
cross-checked with Icy Veins, method.gg, mobalytics). The GAPS come from
Forever's conversions: Strength = 2 AP for warriors, paladins, shamans and
druids; 1% crit per 20 Agility (29 rogues, 53 hunters); 1% hit/crit/haste
costs about 14 main-stat points on an item; spell power about 0.86.
Checked October 2026 on the beta, where guides called the numbers guesswork.

| Class (spec) | Order |
|---|---|
| Warlock (Affliction) | SP > Hit > Int > Spi > Crit > Sta > Haste |
| Mage (Fire/Frost) | Hit > SP > Spi > Int > Crit > Sta |
| Priest (Shadow) | SP > Crit > Hit > Int > Sta |
| Rogue (Subtlety) | Weapon > Hit > Agi > Crit > Str > Sta |
| Hunter (Marksmanship) | Weapon > Agi > Spi > Int > Sta > Hit > Crit |
| Warrior (Fury) | Weapon > Hit > Crit > Str > Agi > Sta |
| Paladin (Retribution) | Weapon > Hit/Exp > Crit > Str > SP > Int > Agi |
| Shaman (Enhancement) | Weapon > Hit/Exp > Crit > Str > Agi > Int > Spi > Sta > SP (Nov 13, after the Nov 10 tuning: Blizzard says Strength and attack power) |
| Druid (Feral) | Weapon > Hit/Exp > Crit > Str > Agi > Sta > Spi > Int > SP |

## Launch (November 4, 2026, 6 PM Eastern)

The beta ended October 23, 1 PM Eastern; character creation opens October 27, but
that's name reservation only: you can't enter the world, so addons don't run. Every
in-game check below (and the DaylightUI layout restore, which needs the new character's
folder) waits for launch night. Installing files into the AddOns folder works any time.
The dev folder is C:\Users\koult\Documents\GearPath-dev (moved out of the WoW folder;
older notes and check-ins may still say C:\World of Warcraft\GearPath-dev).

- [x] Live client found: `C:\World of Warcraft\_forever_` (wowf 1.60.1.70532, the
      beta's build, so `## Interface: 16001` holds). Check again on October 27 and
      at launch: a patch can raise it.
- [x] GearPath 0.7.0 installed into `_forever_\Interface\AddOns\GearPath` (October 23).
      Questie (QuestieDB) must be installed there too.
- [ ] Re-read the class guides for launch numbers; retune Data/Classes.lua, rerun the weights check.
- [ ] Check QuestieDB and ForeverDungeonJournal for launch updates (new dungeons,
      entrances, renamed items); rerun the harness and the real-data queries.
- [ ] Check the game's API still has what GearPath uses (C_Item, C_TooltipInfo,
      TooltipDataProcessor, C_Map pins, C_MerchantFrame, UnitStat and the stat functions).
- [ ] In game: `/gp status` for the real scan time and memory on launch data.
- [ ] Koulta runs `/gp report` once he reaches level 50 on live: errors should be 0; note the speed and memory.
- [ ] CurseForge screenshots (Character with stats panel, Route, a tooltip, Settings).
- [ ] Rebuild the release zip and update the CurseForge description and CHANGELOG.md.
- [x] Installed: the live AddOns\GearPath is a link to this folder's addon\, so the dev copy
      IS the installed copy (0.7.2 on October 29). New files (ZoneData.lua, Skin\Ellesmere.lua,
      Media\icon*.tga) need a full game restart, not /reload.
- [x] Real-data class sweep on 0.7.1/0.7.2 with QuestieDB 1.0.9: 204 runs, 0 problems (October 29).
- [ ] In game: `/gp zones` should say QuestieDB's data is in the shape GearPath knows, with
      "names agree" counts; `/dump C_Map.GetMapChildrenInfo(947, nil, true)` should list zones
      (the game fallback's root map; if empty, find Forever's world map id for `ZoneData.ROOT_MAPS`).
- [ ] In game: `/dump C_Item.GetItemStats(link)` on a "damage and healing" item (does the client
      report Healing apart?) and on Bloodvine Vest (does "2.0% hit" come back as 2 or a rating?).
- [ ] Recheck `Classes.HIT_CAP` and the racials against launch notes.
- [x] GitHub: noreply commit email set; LICENSE (now GPL-3) at the root. Repo: github.com/Koulta/GearPath.

## Review, November 9, 2026 (0.7.16)

Koulta asked for a once-over on Fable's trial. What was checked, and what it found:

- **Databases on his PC**: QuestieDB 1.0.13 (contract 4, zones OK: 129 dungeons, 129 entrances),
  ForeverDungeonJournal 1.7.4 (every field GearPath reads still there; `queries/gp_journal.lua` OK),
  ProfessionDB 1.9.1 (unchanged since the Nov 7 fixture), EllesmereUI 9.8.3, Interface 16001.
  Real-data sweep on 1.0.13: 210 runs, 0 problems, before and after the fixes.
- **Online**: Blizzard hotfixes Nov 5 and 6 (nothing GearPath models; Tanning Rack skill 140 -> 125 is
  ProfessionDB's to pick up). Class tuning announced for Nov 10 (Kaivax, Nov 6): Enhancement to have
  Strength always its strongest stat and not prefer caster gear (GearPath: str 1.0, int 0.55, sp 0.45:
  already that way; recheck once the hotfix text is out), pet durability, Affliction's Wrack vs DoTs
  (no stat change). Hit caps: method.gg (Oct 6) still 5% attacks, 4% spells, 24% dual wield vs your
  level; no official numbers. Icy Veins' Forever pages couldn't be fetched (the site refused).
- **Forever names**: a character has a first and a last name. UnitName("player") gives the first
  ("Koulta"); addon messages arrive under the full name ("Koulta Lorn"). Seen in his SavedVariables:
  231 of 268 shared sources were his own echoes, each marked trusted. Fixed with a per-session mark
  on every message (Share.mark, the "I:" piece; older versions skip it) and GP.char.shareNames.
  Learn.Me() is the character's GUID now.
- **Ratings**: the stat table gives hit/crit/dodge/parry as ratings at flat rates (Gear Judge 3.2.11
  GetGearPower: hit 10, crit 14, dodge 12, parry 20; senseos.gg from client 1.60.1.70862: hit 10,
  crit 14, dodge 12). Items.RATING_PER_PERCENT. The tooltip's percentage still wins.
- **Dungeon panel**: PLAYER_REGEN_ENABLED now retries (zoned in in combat). Known limit: Scarlet
  Monastery's wings are one instance name ("Scarlet Monastery"), so the panel lists all four wings
  there; the same for Dire Maul, Stratholme and Blackrock Spire if the game names them as one.
- **Not explained**: his saved file has no crafting records (learned.items[*].c) after three days with
  Tailoring. Other Forever addons use the same calls (GetTradeSkillLine, GetTradeSkillItemLink,
  TRADE_SKILL_SHOW), so either the window wasn't opened since 0.7.10 or GetTrainerServiceSkillReq /
  the trade skill calls answer differently. Ask him to open the Tailoring window, /reload, and read
  SavedVariables\GearPath.lua again.
- His Show: filter has drop, craft, rep, vendor and pvp unticked (his choice; the dungeon panel
  ignores Show:, on purpose).

## Crafted gear (0.7.10)

QuestieDB has no recipes. Learn.lua reads the profession window (TRADE_SKILL_SHOW/UPDATE:
GetTradeSkillLine, GetTradeSkillItemLink) and trainers (TRAINER_SHOW/UPDATE:
GetTrainerServiceItemLink, GetTrainerServiceSkillReq, category "used" = known) into
learned.items[id].c[profession] = { k = { [Name-Realm] = true }, r = skill, t = trainer, m, x, y }.
Only professions the character has (GetSkillLineInfo); never shared. Sources.CraftSource turns
it into a "craft" source: known (effort 1, route group "Craft it yourself"), trainable now
(effort 1, pin on the trainer), or needs "Tailoring (75)" (Needs something first). Every scan
adds learned crafts (addLearnedCrafts). Trainer recipe tooltips: hooksecurefunc on
GameTooltip.SetTrainerService. Untested in game until Koulta opens a trainer.

## ProfessionDB and simpler tooltips (0.7.12)

Crafts.lua reads LibProfessionDB-1.0 (the ProfessionDB addon, OptionalDeps) through LibStub:
an item index built once (2,511 Forever recipes; never-implemented ones left out), professions
matched by name (GetSpellInfo of each profession's spell vs your skill lines). Sources.CraftSource
merges per profession: Learn.lua's trainer skill and place win; ProfessionDB's skill is marked
unconfirmed ("Tailoring (75?)"). How the recipe is learned (Sources.RecipeWay): ProfessionDB's
trainer list -> nearest friendly trainer QuestieDB can place; else the recipe item's own QuestieDB
vendors / quest / drops; else ProfessionDB's vendor / quest / drop lists; else "random drop" or
"not in the database yet". Known: Learn.lua's profession window, auto-taught (AcquireMethod 1), or
IsPlayerSpell. Effort: known 1; needs 2; trainer/vendor with a place 1; quest or named mob 2;
random or unknown 3. addCrafts adds crafted items QuestieDB doesn't hold (level window when it does).
Real-data run Nov 7: ProfessionDB's Forever files read as TEXT into a fixture
(scratchpad/pdbtools/make_fixture.py, 2,511 recipes, 1,170 source lists) behind a stand-in of the
library's lookups; 8 class/profession mixes on QuestieDB 1.0.11, 0 problems (professions, skill vs
needs, other-faction NPCs, never-implemented recipes). Speed with it: rescan 87 ms vs 67 ms.
Tooltips, settled Nov 7 after several rounds (Koulta: "location, % +/- better than equipped", from
a mockup he okayed): "GearPath (Affliction)  +12%" (or -8%, same, empty slot, equipped) and one
"where" line; the colour is the verdict. "same" when |delta| < Score.MIN_POINTS (+100% of almost
nothing). A 0-100 rating was tried first and dropped: it needed a reference the tooltip can't show.
Don't change tooltip wording again without a mockup Koulta has okayed.

## Tooltip wording (0.7.11)

Read through every tooltip shape on the real QuestieDB (a level-14 Horde warlock dump:
scratchpad tips.lua = sweep.lua's setup + Tooltip.Add on one item per shape). Unscored
items get Tooltip.QuickEval (CanUse + class limits + Score.Upgrade; never a tier). Known
data quirk: QuestieDB marks Master Sergeant Biggins (12781, Alliance PvP vendor) "AH".

## Version history (short)

- 0.4.8 – personal release after two days of real play.
- 0.5.0 – review and wording pass, precise map pins (dungeon entrances, first
  quest givers), class weights retuned, NPC/mob and wand tooltip lines, pins
  that clear on arrival, vendor and level-up chat notes, upgrade toast,
  addon list button counts, race background behind the model.
- 0.5.1 – stats panel under the model, with a preview of what a tried-on item changes.
- 0.5.2 – minimap button (click: open, right-click: Settings, drag to move) and a key binding (Bindings.xml).
- 0.5.3 – item levels on the slots of the game's own Character window.
- 0.5.5 – tested as every class and as Alliance: dual wield learned at 10 (rogues) or 20 (warriors, hunters); the stats panel ranks main stats first on a tie; "Off-hand DPS" label.
- 0.5.4 – reads items in every Classic client language (Data/Locales.lua, from LOCALE_RESEARCH.md); "Requires" and damage-per-second lines follow the game's own templates; PvP rank names from the game.
- 0.6.0 – launch release: Put it on (bag gear, Bind on Equip warning), open-world rare watch, weight sharing (GP1 strings, read only), controllers (D-pad/A/B/X/Y/shoulders; ConsolePort's cursor), draft machine translations of the window (Data/Text.lua; "English text" setting), `/gp report`, spawn summaries cached (first scan about 3x less work), saved sources capped (shared: 60 days, 2000; yours: 4000), speed and memory in `/gp status`. CHANGELOG.md in the addon.
- 0.7.0 – every class and spec: specs per class (tanks, healers; `/gp spec`), weapon training
  (Training.lua: "Learn Staves first" with the weapon master, the Route pins the trainer;
  Mail/Plate/Shield/Dual Wield send you to the class trainer), weapon speed and type per
  spec, weapon racials, Forever's weapon changes (druid polearms, rogue one-handed axes,
  no hunter thrown, polearms from 20), Relic label, scan race fixed (`Sources.gen`).
  Swept on the real QuestieDB: 108 runs plus specs, 0 problems.

- 0.7.1 (unreleased, October 23) – review fixes: weapon DPS priced from AP (was about half),
  racials removed, the two hands one choice on the Route (no 2H + shield; no double count),
  second ring/trinket against the stronger one, Unique, damage-and-healing counts as Healing,
  hit cap, expertise line, tooltip percentages win, worn gear not yet loaded isn't an empty
  slot, LEARNED_SPELL_IN_SKILL_LINE, controller not toggled in combat, one Bind on Equip
  confirmation at a time, `/gp zones` + ZoneData.lua (QuestieDB zone tables checked, game
  fallback), MIT license.
- 0.7.2 (October 29) – EllesmereUI look (Skin/Ellesmere.lua, its published skinning API;
  bag upgrade arrows via EUI_Bags.RegisterItemOverlayIcon; no second set of Character-sheet
  item levels when its sheet is on), new icon (Media/icon.tga, icon_round.tga, plugin.tga),
  11 weights from Sharpie's Gear Judge (see Stat weights), sharing hardened (label, map check,
  count cap at 8, in-session item cap), Survival hunter spec (melee in Forever; Shaman has no
  tank spec in Forever, so none was added: tanking is an Enhancement option), GPL-3. Includes 0.7.1.

- 0.8.0 (November 2026) – custom stat weights made easy to find (header link with a pencil,
  stats-panel link, defaults beside each weight, custom sets up to 8, Reset this spec), dungeon
  checklist (Loot.state, kept 2 h through a wipe), dungeon quests in the loot panel, loot toast
  (UI/Toast.lua), Route Group by place/slot and This zone only (Plan.Here: zone by map, dungeons
  by entrance, bags always), loot roll help (UI/Roll.lua, GroupLootFrame1-4), safe to sell
  (Score.SafeToSell: every spec incl. custom sets via Score.UpgradeAs, never trinkets, tools,
  epics, statless gear, unsellable; coin on the game's bags and EllesmereUI's, UI/Sell.lua),
  level-up "new upgrades" line (Notes: counted once scorings settle, Notes.SETTLE), Scarlet
  Monastery wings (Waypoint.WINGS: uiMapID 302-305 -> "Scarlet Monastery: <wing>", drops filed
  under the whole monastery go by boss, Loot.WING_BOSSES or the journal), Enhancement Int 0.4,
  SP 0.3 after the Nov 10 tuning. All wording okayed by Koulta Nov 13 from mockups.
  Found in game test: Forever's client blocks an addon registering COMBAT_LOG_EVENT_UNFILTERED
  (the "GearPath has been blocked from an action" box on every load; taint.log named
  DungeonLoot's RegisterEvent even inside pcall). Boss deaths now come from UNIT_HEALTH /
  target / mouseover / boss units, LOOT_OPENED's corpse GUIDs and ENCOUNTER_END. The harness
  fails any test run that registers an event in H.PROTECTED_EVENTS (wow.lua).
  0.8.1 (Nov 14, OrtusX): item loading asks at most Items.IN_FLIGHT (40) at once and retries
  (Items.TRIES) instead of dropping after 15 s; a slow server had left lists nearly empty with
  Look ahead 10. Reproduce with queries/sweep.lua: ASYNC=1 RATE=15 AHEAD=10 SOON=5 (before the
  fix: 28 Best now instead of 149). CLICKS=1 clicks the settings up as a player does.
  0.8.2 (Nov 14, OrtusX's /gp report: ruRU, "Items.lua:245: invalid capture index", gear 1460/2):
  Russian ITEM_REQ_REPUTATION uses numbered slots (%1$s); the old escape left "%1" in the pattern,
  a back-reference, so every item build errored. All game format strings now go through
  GP.FormatPattern (Core.lua), which handles %n$s/%n$d, literal %%, and falls back if invalid.
  0.8.3 (Nov 14, OrtusX's Ruby-Adorned Blade, Rogue 24, Look ahead 10): Worth chasing buckets sort
  by Score.ChaseValue (gain minus 5% per level until usable, floor 25%); Best now unchanged.
  Quests with no start borrow a same-name quest's start (Sources.SameNameStart), using QuestieDB's
  quest-name index built in its own job (BuildNameIndexAsync) so no 0.3 s hitch; the first scan
  of a session reruns once it's ready. queries/sweep.lua: ITEM=id explains one item; HOOK=file.
  0.8.4 (Nov 15, Koulta's empty off-hand / Raptor's Gaze): Worth chasing buckets put gear you can
  wear now first for an empty slot (Score.Worn false); Route picks carry Plan.alts (next 2, kind
  "more" toggles kind "alt" rows, Plan.open per slot group); empty-slot gains read "new (+N)" in
  lists (approved wording). The sweep guesses item slots from names, so it can't judge off-hands
  like Raptor's Gaze; check those in game.
  0.8.5 (Nov 15): /gp snapshot (Sources.Snapshot) saves real item details (slot, type, levels,
  GetItemStats, tooltip lines) into GearPathDB.snapshot; queries/sweep.lua SNAPSHOT=<saved file>
  uses them instead of guessing slots/stats from names (unknown misc armour isn't guessed as a
  trinket then). "/gp snapshot off" removes it; it saves after 60 s whatever is missing.
  Learn.lua reads the modern Professions window (C_TradeSkillUI: GetAllRecipeIDs, GetRecipeInfo
  .learned, GetRecipeOutputItemData / GetRecipeItemLink / GetRecipeSchematic; profession name from
  GetBaseProfessionInfo); before this no crafting record was ever saved on Forever.
  Tooltip.Add: a link with a random suffix (Items.SuffixOf, 7th field) is scored from the link
  (QuickEval) and merged into the list's evaluation, keeping the source.
  ReportLine resolves the look from the setting when the window isn't built yet.
  0.8.6 (Nov 15, the deep check; real-item numbers from Koulta's /gp snapshot, 1,061 items):
  - Scorn added to Loot.WING_BOSSES (Graveyard); UI.Describe names a winged dungeon's wing for a
    boss filed under the whole dungeon (Loot.BossWing).
  - Random suffixes: Score.Upgrade's "it's what you wear" test is worn(e, rec): same id AND same
    suffix (a plain list copy still counts as worn). Sources.applyBags scores the bagged link's own
    record (entry.plainRec keeps the list's; restored when it leaves your bags; bagLink follows a
    changed link). Tooltip.Add and Toast.Looted evaluate the link itself whenever its suffix isn't
    the one the list scored. Check doesn't call a suffix name a rename.
  - Items.Tick: late items are listed before any is given up on (arrived() -> pump() -> ask() added
    keys to `waiting` while pairs() walked it: undefined in Lua).
  - Stat table: ITEM_MOD_<SCHOOL>_DAMAGE_DONE_SHORT is Forever's key for one school's spell damage
    (54 of 1,061 items); read from the table now, so it counts in any client language.
  - Check: required level 1 = no requirement (Forever's quest rewards; the database carries the
    quest's level): no "changed" warning. Was 12 of a level 33 warlock's 398 upgrades.
  - Learn LOOT_OPENED: filed only under the loot's own creature id (GetLootSourceInfo); the target
    lends its name only when it is the corpse. Name-only drop records are removed at load.
  - Notes: the level-up "N new upgrades" line waits for Sources.status == "ready".
  - rec.effect (a "Use:" or "Chance on hit:" line): never Safe to sell. Bag arrows (E.BagUpgrade)
    only for gear at or under your level. Slots.Label returns one value. ZoneData.readTable never
    runs QuestieDB's table text unless setfenv took.
  - UI/List.lua "alt" rows: SetTextColor got QualityColor's 4 values (the 4th a hex text) and the
    game refused it, so 0.8.4/0.8.5's option rows drew blank. run.lua now builds and fills a real
    row of every kind (the fake's colour check only helps for rows that get drawn).
  - rec.effect is "use" / "proc" / "both"; Tooltip.Add adds "Has a ... effect GearPath doesn't
    count" (wording A, Koulta, Nov 15). Sources.HOLIDAY[name] -> src.holiday ("Hallow's End only",
    Scorn), shown by UI.Describe. Share keeps reporters as Share.Code(name) ("#" + 8 hex);
    Share.CodeNames converts old names at login; ForgetReporter clears either form.
  - queries/sweep.lua POST=<file>: a script run with (GP, results, H) once scored.
  0.8.7 (Nov 16, the second deep check; every file read line by line):
  - Sources.addLearned(level, ahead): gear in db.learned.items / db.shared.items with a q/d/v
    source that QuestieDB doesn't list at all gets an entry (entry.fromLearned); run after
    addCrafts in the scan's done step and in the no-database path; applyBags keeps them. Before
    this such gear lasted only until the next scan.
  - Items.FromLink rereads a record marked partial (only Items.Get did); reread() asks for a
    rescore when it completes; Score.Run rereads partial worn/bag records. Items.LINK_MAX = 800:
    the link cache starts over past it.
  - Score.ChaseBefore(a, b, level): the Worth chasing order as one strict order (near before far,
    empty usable slot first, then ChaseValue, then better()); the old pairwise rule could cycle.
    better() and every UI.SORTS sorter end in an id tie-break.
  - UI.FindInBags(id, want): the exact link first. Settings weight box: decimal comma.
    Locales.SchoolWord strips "." and the full-width stop as whole characters.
    sharedSources shows a sender's name for a source only if trusted or two agree (48 chars max).
  - harness: SetText / AddLine / AddDoubleLine reject wrong argument types; H.halfTooltip[id];
    run.lua "draw everything" (every row of every list on every page, tooltips, Describe).
    harness/fuzz_test.lua <addon> CLASS [seed] [Alliance] (ROUNDS=n): 260 made-up items, random
    level / gear / bags / spec / settings, checks scores, tooltips, rows, route and sort order.
    queries/post_draw.lua + queries/sweep_all.sh <QuestieDB> [snapshot]: 126 characters on the
    real database, every tooltip, source text and row drawn.
  0.8.8 (Nov 16): Plan.addGroup adds the "more options" rows only for g.bySlot (Koulta: by place
  they listed another dungeon's items under this one).
  0.8.9 (Nov 17): DungeonLoot resizes from 8 handles (Loot.HANDLES; edges 6 px, corners 12 px):
  Loot.StartSizing/Sizing/StopSizing keep the opposite edges, clamp to MIN/MAX_W/H and save
  GP.db.window.lootSize {w, h}; at a saved size the list has no MAX_ROWS cap and scrolls in
  f.view (skin.Scroll). Ctrl-drag the corner grip = the old zoom (StartResize/Resize). Right-click
  any handle: Loot.ResetSize. pinTopLeft no longer multiplies GetLeft/GetTop by the scale.
  0.8.10 (Nov 19, Koulta's Nov 15 request): the dungeon checklist goes by run. Loot.CopyOf(guid) reads
  the zone UID (5th GUID field); Loot.Saw on target/mouseover/loot sources: another copy = Loot.NewRun
  (dead/deadIDs cleared, got kept). CHAT_MSG_SYSTEM INSTANCE_RESET_SUCCESS for this dungeon = NewRun.
  Build leaves out st.got items (no more check marks); a group with no items isn't listed. A dead boss
  with items left: dimmed + "Killed, didn't drop: run again for another chance." Tries per item in
  GP.char.lootTries (+1 when its boss newly dies, cleared on Loot.Got). L["done"] removed.
  Weapon style (r173ym0n28711, CurseForge Nov 19): Classes.STYLES any/two/shield/held/dual, kept per spec
  in GP.char.weaponStyle[specKey]; spec.style is the default (both Protection specs: "shield"; custom
  sets copy their base's). Classes.Styles(class) offers only what the class can use. FitsStyle(equipLoc,
  offHand) is checked in Score.CanWear, at the top of Score.Upgrade (so QuickEval tooltips too) and for
  the off-hand slot (a one-hander there only for "dual"). Ranged/wands untouched. Real-DB check, Warrior
  36: Protection no longer asks to train two-handed weapons. Settings row "Weapons" under Spec.
  0.8.11 (Nov 20, Koulta): UI.StyleButton, "Weapons:" (the line's font) + a 24 px icon framed in the look's accent (white on hover), right of the Stat weights button (UpdateSub
  leaves room for both). UI.StyleIcons(style, class): icons from weapon-skill spells (GetSpellTexture of
  201/198/1180/202/197/199/227/9116/674/3127), themed by class (caster two-hander = staff); the off hand
  as a corner badge (shield, or INV_Misc_Book_09 for held items). Click: skin.Menu of Classes.Styles()
  with UI.StyleLabel (inline |T icons). Refreshes on WeightsChanged.
  0.8.12 (Nov 21): Weapon types: Classes.TYPE_ORDER / WeaponTypes(class) / UsesType(sub, spec) /
  SetUsesType; unticked types kept per spec in GP.char.weaponTypesOff[specKey][subClassID] = true.
  Classes.Fits(rec, offHand) = FitsStyle + FitsType, used by Score.CanWear, Score.Upgrade and the
  two-hander partner pass. Settings: a 3-column grid of toggles (icons via UI.SpellIcon of the skill
  spell, names via Training.SkillName). Real DB, Rogue 30 daggers+ranged only: 283 -> 132 weapons
  listed, 0 of a wrong type, Fist Weapons no longer suggested for training.
  Quest pick: a choice the game marks unusable is still judged when Training.Need says only a weapon
  skill is missing; QP.Why adds ", Learn X first" (existing strings, no new wording).
  /gp snapshot also saves worn (per slot id: link without colour/name, stats, tooltip lines), class,
  level, faction, spec, weaponStyle, weaponTypesOff. queries/sweep.lua: SNAPSHOT=... alone sets
  CLASS/FACTION/LEVEL/SPEC and the weapon settings, and wears the gear (GetInventoryItemLink etc.).
  Hit caps rechecked Nov 21: same-level 5/4/24 unchanged (method.gg, Wowhead, classicwowforever.com).
  0.8.13 (Nov 21, Koulta's screenshot): the dressing-room art's bottom files are 128 tall but the picture
  stops ~72 down; PIECES 3/4 now h = 72 with th = 128 for texcoords, ART_H 328, so the cover fit fills
  the panel (seen in game, Scourge art). Doll.MODEL_DROP = 30: the model frame sits 30 lower so the
  feet stand on the floor; SetHitRectInsets keeps its clickable area on the panel (seen in game).
  0.8.14 (Nov 23): Route Zone menu (Plan.zone; routeZone = nil | "here" | zone mapID; old routeHere = "here";
  Plan.ZoneOf/InZone/ZoneKeys/ZoneName). SM wings: QuestieDB's Forever zones map the whole monastery to
  uiMap 302 and Koulta's Library showed no wing, so Waypoint.WingOf tries the map's name, then
  GetSubZoneText (WING_SUBZONES), then Waypoint.wingSeen (Loot.HintWing on a targeted/moused-over wing
  boss; cleared on a new run or leaving), and only last the classic 302-305 table. /gp report: "map <id>
  <name> in <instance> #<id> = <GearPath's place>" (Sources.MapPart). In-game wing check still to do.
  0.8.15 (Dec 1): Off-spec on tooltips (CurseForge r173ym0n28711, "off spec in the tool tips ...
  Prot/Fury or Resto/Feral"). GP.char.offSpec = spec key; Classes.OffSpec/SetOffSpec (fires
  OffSpecChanged); Tooltip.OffSpecEval (Score.UpgradeAs, cached by link) and AddOffSpec; Settings.offPick.
  Wording "Off-spec (<spec>)  +N%", white/grey, okayed from a mockup. Roll.Verdict tries it first.
  Hotfix Dec 1: Don Julio's/Rodrigo's Bands share an equip category: Items.LimitCategory reads
  "Unique-Equipped: <group> (1)" (ITEM_LIMIT_CATEGORY_MULTIPLE or English) into rec.unique =
  "cat:<group>"; Score.SameGroup keeps Upgrade's ring target on the worn group-mate and BuildPlan's
  second ring out of the first's group. Stamina 15 hp/point: weights left alone (tanks already have it
  as the top stat; others use it as a tiebreaker).
  Open (not code): QuestieDB 1.1.0 has 104 gear-dropping NPCs with no spawn, zone or level (about
  86 of them Forever's new ones): their drops read "location not in the database yet" without
  ForeverDungeonJournal. Hit caps (5% / 4%, dual wield 24%) are still the October beta's numbers
  (method.gg, Oct 6); no post-launch source found Nov 15.
  Bag marks for DaylightUI's bags and Baganator: UI/BagMarks.lua through Baganator.API
  (DaylightUI_Bags answers it while Baganator is off; its Plugins.lua/API.md, read as text).

## Done in 0.6.0 (the list agreed on October 20)

1. Saved shared/learned sources capped. 2. Put it on. 3. `/gp report`. 4. Speed check
(again on launch day). 5. Weight sharing. 6. Open-world rare watch. 7. Changelog (screenshots
at the November 6 check). 8. Controllers and translations.

## Done in 0.7.0 (the sweep agreed on October 23)

1. Class-by-class sweep on real data. 2. Weapon trainer marks. 3. Unique rings (already
right: nothing worn or picked twice; tests added). 4. Specs. 5. Weapon speed. 6. Racials.

## Done in 0.7.2 (October 29)

1. Class sweep on 0.7.1 with QuestieDB 1.0.9. 2. Security review (SECURITY notes below).
3. Numbers pass vs Sharpie's Gear Judge. 4. EllesmereUI. 5. Icon, GPL-3, CurseForge page.

Security review, October 29: no code from outside runs (QuestieDB's zone tables run in an
empty environment, ZoneData.readTable); weight strings and shared records are pattern-matched,
range-checked and length-capped; names can't carry `|` escape codes; Put it on refuses in
combat, only acts on a click and only on your bags' items; `/gp report` has no character name;
the public share channel is opt-in. Fixed: player-only sources labeled, reported pins checked
against the game's maps, reporter count capped at 8, in-session new-item cap.

## Not checked in game yet (needs the player)

- Controller buttons (no controller here): open GearPath with gamepad mode on, try D-pad/A/B.
- Put it on with a real Bind on Equip item: the game's own confirmation should appear.
- A translated client (only English was played).
- Open-world rare watch on a real rare.
- Weapon training marks (0.7.0, written after the beta closed): on a new character, an
  untrained weapon type should say "Learn ... first" and the Route should pin the master.
  If the game ever answers wrongly about known skills, nothing is marked (Training.Reliable).
- Weapon speed read from real tooltips (the harness parses the beta's tooltip layout).
- The Spec dropdown in Settings and `/gp spec`.
- 0.7.1: ZoneData's game fallback (only used if QuestieDB's zone data changes), the hit cap
  with real gear, Put it on with two Bind on Equip items, a weapon skill learned clearing its mark.
- 0.7.2: the EllesmereUI look (Settings > Look > EllesmereUI, reload), GearPath's tooltip lines
  under EllesmereUI's tooltip skin, the arrows in its bags, its Character sheet with no
  doubled item levels, and the new icon on the minimap button and in the addon list.

- 0.8.0: the roll line on a real Need/Greed window (frame names GroupLootFrame1-4 and
  .rollID are the classic UI's; if Forever's differ, nothing shows), the coin on the game's
  own bags (ContainerFrameNItemM), Scarlet Monastery wing detection (uiMapIDs 302-305 from
  C_Map.GetBestMapForUnit inside), the level-up line on a real level.

## Later ideas

- Translate item tooltip lines and chat messages; native-speaker corrections of the drafts.
- Auction House upgrade scan (after launch).
- Opt-in `/gp export` plus a merge script, toward GearPath's own crowd-sourced database (after launch).
- 0.9.0: group-aware loot, Auction House upgrades. Alts tab (snapshots of each character's gear, bags and bank; include
  or remove), gear for alts (any tradeable item on any character, scored for every alt in
  each spec), Questie's data built in as a fallback (only with the Questie team's OK).
- Leveling curves (weights that change with level), as Gear Judge has: needs a design pass.
