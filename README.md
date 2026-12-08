# The Fields of the Dead
A mod for Baldur's Gate: Enhanced Edition

# The Fields of the Dead
A mod for Baldur's Gate: Enhanced Edition and Baldur's Gate: Enhanced Edition Trilogy (EET)

## Status
The mod is currently under development. It will likely be broken down into additional subcomponents. EET support has been added. Install runs on copies of an EET v15.0 game and a BG:EE + SoD game completed without errors.

## Installing on EET
1. Install EET (v15 or later) on BG2:EE as usual and keep the `EET` folder in the game directory.
2. On EET the mod's changes to files shared by all three campaigns (spells, items, creatures, rules tables) also apply to Shadows of Amn and Throne of Bhaal. The "Set the XP cap to 400,000" tweak is only offered on EET when the BG1 XP cap is lower than 400,000 (EET sets it to 8,000,000), and then only raises that BG1 cap. "Remove the XP cap" is offered.

## AI choice and Sword Coast Stratagems
The main component comes in two versions, and you install one of them:

- **With FotD's creature AI** (component 100): the mod as before. FotD replaces or extends the combat scripts of many of the game's creatures.
- **Without custom AI for the game's original creatures** (component 150): meant for use with Sword Coast Stratagems (SCS). SCS replaces the game's standard combat scripts (WTASIGHT, SHOUT, MAGE5 ...) with its own AI, but only on creatures that still have them. In this version, the creatures that were already in the game keep their own scripts: FotD does not change their script slots, does not patch their combat scripts and does not overwrite game scripts with its own versions. FotD's new creatures still use FotD's AI. Non-AI script changes are still made (the Ulcaster slime counter, XP for opening locked containers, Viconia's magic resistance by level), and so are FotD's quest, area, dialogue and spell scripts.

  What you lose with 150: the original creatures do not use the new abilities, potions and spells that FotD gives them unless SCS (or the game's own AI) does; for example, greater basilisks no longer use their poison breath. Install SCS after FotD.

## Optional components
- **Optional tweaks** (101–113): XP cap, Boo, Edwin's amulet, traps and locks, as before.
- **Shop options** (200–202): unlimited FotD scrolls at the scroll merchants, unlimited ammunition, unlimited potions and wands.
- **Spell icons** (241, 242): new icons for FotD's 31 new spells in the flat style of Pecca's Remastered Spell Icons, in that mod's BG colours (241) or IWD:EE colours with green summoning spells (242). They need that mod's core component installed first, because it changes the interface so the larger icons fit. Not installing either keeps FotD's normal icons.
- **Description options** (210–231): an "ITEM SOURCE / SPELL SOURCE" line in descriptions; a journal list of the shops that sell FotD goods; quest walkthroughs in the journal with yellow map markers, either when each quest starts (230) or at the start of the game (231).

Spoilers: [FotD-VENDORS.md](FotD-VENDORS.md) lists every shop FotD changes, with items and prices. [FotD-WALKTHROUGH.md](FotD-WALKTHROUGH.md) covers Taerom's full plate mail and Battle of Bones (area codes AR2500/AR2501 on BG:EE, BG2500/BG2501 on EET, linked to Ulgoth's Beard on the world map).

## Support
Feel free to report any issues here, or on the [PPG board](https://forums.pocketplane.net/index.php?board=54.0). 

## Description
The Fields of the Dead is a mod that seeks to expand and renew the game. The first part of the mod brings the game closer to the AD&D 2E rules which have been updated to the extent the Infinity Engine allows it. The focus here is on adding more options and details to the things that have been simplified, as well as introducing things that were never implemented.

The second part focuses on adding a lot of new content to the game. There are new spells for both wizards and priests covering all spell levels, numerous magical and mundane items, and many new creatures, all of which are fully integrated into the game. Enemy NPCs make use of the new spells and items, stores carry the items, and the new creatures can be found in the existing areas. A new area for experienced parties, called Battle of Bones, has also been added to the worldmap.

The third part is concerned with improving the AI throughout the game, both to make enemies more challenging but also to make them behave more like player characters would. NPCs co-operate, use items like potions and scrolls, and have access to all the spells in the game instead of just a few spells. They use spells to protect and heal each other, and will not waste powerful spells on weak enemies.

# The Fields of the Dead change log

## v4.4.1 (2026-12-08)

- Finished the code the original author left commented out ("TODO"): Oil of Fiery Burning, Potion of Explosions and Potion of Firebreath now match their FotD descriptions (prices 1,000 / 1,100 / 1,000 gold; 5d6 save vs. spell, 6d6 save vs. breath, 5d10 save vs. breath, all half damage on a save).
- Winter wolf breath (WOLFWI1): range 11, no to-hit bonus, power 1, on games without BG2 content (on EET BG2's winter wolves share the item, so it is left alone there).
- The summoned winter wolves (WOLFWISU, WOLFWWSU) get the same abilities (STR 9, CON 9, morale 13), race and class as FotD's winter wolf; their hit points, scripts and breath stay.
- Slow Poison innate (SPIN102): ten versions for caster levels 1-10; the target is also immune to poison for 2 rounds plus 1 round per level and glows green. The description gets a line saying so (@1160).
- 29 beneficial and caster-targeting spells (SPIN101-121, priest and wizard buffs) ignore magic resistance; only the bypass flag is set, dispel behaviour is unchanged (the original block would also have made every effect dispellable).
- Doppelganger AI (DOPDOP, DOPDUR, DOPFUE, DOPISL, DOPKIE) now installed with component 100; the shape-change target D2FUE (no such creature) is now DOPFUE.
- Found while testing: ALTER_ITEM_EFFECT checks neither headers nor global effects unless told to, so FotD's old Sunfire scroll patch (SCRLAL, opcode 146 to 148) never did anything. The scroll works as it is, so it stays unchanged; the comment in the tp2 says so.
- The Skull Trap immunity file comment "TO DO: REPLACE SPWI313 WITH THE NEW FILENAMES" is answered: FotD keeps the SPWI313 names, nothing to rename.
- New FotD-SPELLS.md: the 31 spells player characters can learn, with file names and full descriptions (new documentation rule).
- FotD-WALKTHROUGH.md: new reputation section (FotD changes no reputation anywhere: total gain 0, loss 0).
- README "Unused code" replaced by "Code the original author left unfinished"; EET-COMPATIBILITY.md updated.

## v4.4.0 (2026-12-08)

- New component 160: FotD's seven Icewind Dale spells (Curse, Sunscorch, Cure Moderate Wounds, Righteous Wrath of the Faithful, Cat's Grace, Mordenkainen's Force Missiles, Summon Shadow) for player characters. Install it before the main component (100 or 150), which reads the choice. Without it these spells stay in the game for FotD's creatures only: HIDESPL.2DA hides them, the Class Spell Tool skips them, and their seven scrolls are not sold, placed in shops, given to creatures or put in treasure tables (the random treasure cells get a scroll of the same level and type instead).
- Fix (crossmod): if IWDification, Sword Coast Stratagems or another mod already installed one of those seven spells under the same SPELL.IDS name, FotD now uses that spell instead of overwriting it with its own copy (ADD_SPELL with the same name, type and level overwrites). New function `fotd_iwd_existing` in `FotD/lib/fotd_functions.tpa`.
- New component 9230: scrolls of all divine spells, the base game's and every mod's as far as they can be found, at temples and scroll sellers (spell levels 1-5 in BG1, 1-6 in SoD, 1-7 in BG2), with the scroll stock choice of 200 or 9200-9203. BG:EE and EET. Shared library `FotD/es_divine/es_divine_all.tpa`.
- Tweaks Anthology's "Casting <spell>..." line for FotD's 31 spells player characters can learn (shared `FotD/lib/ecw_lib.tpa`; also read by the late mod "Explicit Cast Warnings for Mod Spells").
- Skills and Abilities' Swiftblade: FotD's haste items HASTER, RETRIEV and PLAT60 and its contingency haste spell are registered (shared `FotD/lib/esm_swiftblade.tpa`; does nothing without S&A).
- Fix: the door into the house AR4502 (BG4502 on EET) from AR4500 sent the party to an entrance named "AR4502" that the area did not have; the entrance is added at the house door.
- Walkthrough journal entries (230/231) are taken out of the journal once the BG1 campaign is over (ENDOFBG1 set: Siege of Dragonspear, or BG2 on EET), so they only show in the campaign they belong to.
- Fix: the way out of that house (to AR4500/BG4500) pointed at "Entrance 2", but FotD's entrance there is "Entrance 02", so the party did not arrive at the door; the exit now names "Entrance 02".
- Fewer overwritten game files (rule of 2026-12-06): IBELT06.BAM, which no FotD item uses, is copied only where the game has none, and FotD's sword icon is installed as FDSW1H60.BAM (its sword SW1H60! points at it) so the game's ISW1H60.BAM stays. Five overwrites are left and listed in the README with the reason.
- Without component 160, TEM4002 (which FotD replaces whole) no longer sells the Icewind Dale scrolls.
- README: new section Console warps with the CLUA command for each of FotD's areas (AR2500/BG2500, AR2501/BG2501, AR4502/BG4502) and how to get back out.
- Spell categories (`C:.7\_notes\spell-categories.md`): Sunscorch listed as an attack from above; FotD has no clouds; Rainbow conjures a bow and is not a prismatic effect.
- Icons: all 30 generated spell icons checked enlarged in every style (sheets `tools/icons/blob-check-2026-12-08-*.png`); Faerie Fire (FDI04) and Ray of Fatigue (FDI28) are hard to read at 30 px.
- `FotD/es_maint/es_maint.tpa` replaced with the current master (same functions).
- New strings @1152-@1157 in `FotD/languages/English/setup.tra`.
- New `tools/make_zip.py` (builds the release zip) and `tools/icons/blob_check_sheet.py` (the enlarged icon sheets).
- VERSION v4.4.0.

## v4.3.0 (2026-11-29)

- New stock group 9225-9228 for FotD's unique potions and wands (1 to 3 copies in the game): Wand of Knock (WAND60), Wand of Armory (WAND61) and Potion of Mirror Image (POTN75). Choices: Infinite Stock (9225), Mod Default, Minimum 1 (9226), Small Number (9227), Enter a number (9228). Not installing the group keeps FotD's own placement.
- The potion and wand stock choices (202, 9205-9208), shop placement (9210) and treasure tables (9215) now leave these three items alone; the old infinite potion and wand lists no longer list WAND60.
- Divine scrolls: the scroll stock choices (200, 9200-9203) also stock FotD's 17 new priest scrolls (levels 1-5) at every temple shop the party can buy from, in BG1, SoD and BG2, with the same stock choice and quantities as at the scroll merchants (new function `fotd_temple_scrolls` in `FotD/lib/stock_scrolls.tpa`).
- New component 9004: the summoned creatures' statistics in the descriptions of Summon Animal Spirit, Summon Shadow and Conjure Elemental (spells and scrolls) are read again from the creature files as installed (Hit Dice, abilities, alignment, HP, AC, THAC0, saving throws), with a note on what can change in play. Install it after Sword Coast Stratagems and other mods that change creatures. New file `FotD/lib/summon_stats.tpa`.
- New component 9023: FotD's remastered-style spell icons without the grey background (needs 241 or 242). Without Pecca's Remastered Spell Icons it replaces the stone-tile B icons with flat ones; with it the icons are already flat. FotD's 31 spell scrolls get their spell's own glyph as inventory icon and ability icon. New file `FotD/lib/flat_icons.tpa`; `tools/icons/make_icons.py` builds the new `BAM_ICONS/<style>/flat` sets.
- Fix (BG:EE with SoD, EET): FotD's Oil of Arabian Nights replaced SoD's Potion of Persuasiveness (both POTN60.ITM), and FotD's sword icon replaced SoD's ISW1H61.BAM. Where SoD is present FotD's files are now installed as FDPOTN60.ITM and FDSW1H61.BAM, and FotD's treasure rows and its sword point at them. BG:EE without SoD, Tutu and BGT keep the old names.
- Fix: the "Tunnel" info point at the end of the duergar cave (AR2501, BG2501 on EET) showed string 26826, which is another text in every game (a journal entry on BG:EE, a line of dialog on EET). It now says the tunnel has caved in. Reported on the PPG forum in 2008 (topic 24906).
- World map: FotD's location moved from (1485,1875) to (1475,1940) in `FotD/Worldmap/bgee/areas.tbl` and `eet/areas.tbl`; at the old place it was 41 px from BD5100. It is now about 100 px east of Ulgoth's Beard.
- Walkthroughs: the EXP sections of the walkthrough journal entries (229-231), FotD-WALKTHROUGH.md and the README spoilers also give each quest's expected gold and other rewards, and the gold total of the mod (none: FotD's quests give items, and the full plate mail costs 15,000 gold).
- `FotD/es_maint/es_maint.tpa` replaced with the 2026-11-29 master (summon note and unique-stock functions).
- New strings @1146-@1151 in `FotD/languages/English/setup.tra`.
- Docs: README.md has new sections World map, Crossmod content, File conflicts, Translations and Unused code; the Support section names the maintainer and keeps the original author's credits. FotD-VENDORS.md, EET-COMPATIBILITY.md, TESTING.txt and FotD-WORK-STATUS.md updated.
- Forums: every PPG board topic that could not be read before was read through archive.org (topics 16648, 16652, 16768, 19027, 21118, 21491, 24878, 24906, 25336, 25692, 29092); the only new bug was the tunnel text above.
- VERSION v4.3.0.

## v4.2.0 (2026-11-28)

- Shop options: the scroll option is now a group of five stock choices for FotD's spell scrolls at the scroll merchants: Infinite Stock (200, as before), Mod Default (9200), Mod Default, Minimum 1 (9201), Small Number, 10 of each (9202), Enter a number (9203). 200 keeps its number, so existing install lists stay valid.
- Shop options: the potion and wand option is now the same kind of group: Infinite Stock (202, as before), Mod Default (9205), Mod Default, Minimum 1 (9206), Small Number (9207), Enter a number (9208).
- Shop options: every stock choice also applies to FotD's own new scrolls (or potions and wands) in the shops FotD changes, including the stores FotD replaces (STO0304, STO0706, STO0803, STO1112A, STO1115A, STO1115B, TEM4002).
- New component 9210: shop placement of FotD's new scrolls and potions in every shop or temple that sells a scroll of the same level and type, or a potion within 1.5 times of the price (skipped for a kind whose Infinite Stock choice is installed). The lists are in FotD-VENDORS.md.
- New component 9215: FotD's new scrolls and potions go into the random treasure tables. The report is in FotD-VENDORS.md.
- New files: `FotD/es_maint/es_maint.tpa` (shared 2026-11-28 library), `FotD/lib/stock_scrolls.tpa` and `FotD/lib/stock_consumables.tpa` (generated from the infinite_*.tpa lists); new strings @1135-@1145 in `FotD/languages/English/setup.tra`.
- Checked, nothing to change: no new creature models (no bestiary entries), no recruitable NPCs (no companion markers), FotD's areas have no teleport soft locks; GitHub, ArcaneCoast.ru and web searches had no new bug reports.
- Docs: README.md, FotD-VENDORS.md, EET-COMPATIBILITY.md, FotDReadMe, TESTING.txt and FotD-WORK-STATUS.md updated. Version v4.2.0.

## v4.1.1 (2026-11-26)

- Documentation: new `FotD/FotDReadMe.md`, a Markdown copy of `FotD/FotDReadMe.txt` with real section headings (the text readme stays). `README.md` stays the short GitHub page.
- Documentation: this change log has one block per version and no subheadings; the release notes (`Release-notes-2026-11-26.md`) were merged into it and removed, and the readme's changelog for v4 and the v2.00 betas is copied below.
- Version v4.1.1. No game files changed.

## v4.1 (2026-11-26)

- Uninstalling on EET no longer leaves game files missing. The main component's scratch copies (`weidu_external/fotd/eet` and `weidu_external/fotd/npcorig`) have files with the same names as game files in override. On uninstall, WeiDU gave the backup of the override file to the scratch copy, so 13 files were not put back on EET v15: DYNAHE7.CRE, KHALID7.CRE, SAFANA7.CRE, VICONI7.CRE, POTN60.ITM, SPWI523D.SPL, STO0706.STO, RNDEQU04.ITM, RNDMAG03-05.ITM, RNDSCR04-05.ITM. The scratch copies are now written without backups (`COPY +`) and deleted when the main component finishes. The EET conversion of the scratch copy is done by `FotD/lib/eet_convert.tpa`, which runs the same steps as EET's `EET_PLATFORM_CONVERSION` but with `COPY +`.
- Olvyn's Class Spell Tool: the placeholder spells SPPR149-SPPR749 are hidden (IS_HIDDEN set in HIDESPL.2DA), so they no longer show up in priests' spell books.
- Text: "an new" -> "a new" (Gloves of Thievery), "a usual halberd" -> "an ordinary halberd", "centre" -> "center" (Battle of Bones walkthrough).
- Changes to optional components: Spell icons are three choices: 240 Normal Icons (Vanilla Style), 241 Remastered BG Style (Red: Offense/Summons, Blue: Defensive/Restorative, White: Utility), 242 Remastered IWD Style (Green: Summons, Red: Offense, Blue: Defensive/Restorative, White: Utility). 241 and 242 no longer need Pecca's Remastered Spell Icons: without that mod they install icons at the game's own sizes.
- Changes to optional components: Walkthroughs in the journal and yellow map markers are now two separate choices, each with Off (default) / On after starting each quest / On at the start of the campaign after the tutorial (after Candlekeep):
  - journal: 229 / 230 / 231
  - map markers: 232 / 233 / 234
- Changes to optional components: Component numbers 230 and 231 now install only the journal entries. In v4.0 they also added the map markers. Install lists that use 230 or 231 need 233 or 234 added to keep the markers.
- Changes to optional components: Each map marker is removed when its objective is done: Taerom's when he hands over the armor, each Battle of Bones group's when the group is dead. For this, the marker components give script names (FOTDBANE, FOTDHHND, FOTDDRAC, FOTDDUER) to FotD's Battle of Bones creatures that have none. The game's own skeletons and basilisk are not changed.
- Changes to optional components: The walkthroughs list the EXP: Taerom's quest gives none; Battle of Bones gives 58,140 kill EXP outside and 92,000 in the Duergar cave (150,140 in all) and no quest EXP.
- Documentation: README.md, FotD-WALKTHROUGH.md and FotDReadMe.txt updated for the new component numbers and the EXP.
- Documentation: New: CHANGELOG.md, TESTING.txt.
- Known issue: If v4.0 is installed on EET, uninstalling it (also to upgrade to v4.1) still has the old problem, because WeiDU uninstalls with the backup records v4.0 made. The 13 game files listed above then end up in `weidu_external/fotd/eet/cre`, `/itm`, `/spl` and `/sto` instead of override. Copy them from there back to override after uninstalling v4.0.
- Known issue: Not tested in play. See TESTING.txt.

- ## V4

- EET support: the installer detects EET and converts the mod's files for it.
- Olvyn's Class Spell Tool is applied to all new spells that player characters can learn. Paladins and rangers can learn FotD priest spells above their normal spell levels if another mod gives them those levels.
- The main component comes in two versions: with FotD's creature AI (100), or without custom AI for the game's original creatures (150, for Sword Coast Stratagems).
- New optional components:
  - Unlimited stock of FotD's spell scrolls, ammunition, and potions and wands.
  - "ITEM SOURCE / SPELL SOURCE: The Fields of the Dead" in descriptions.
  - A journal list of the shops that sell FotD goods.
  - Quest walkthroughs in the journal, with yellow map markers.
  - New remastered-style icons for FotD's new spells (needs Pecca's Remastered Spell Icons).
- Summoned-creature statistics added to the descriptions of Summon Animal Spirit, Summon Shadow and Conjure Elemental.
- Taerom's full plate mail has its own journal quest with a completed entry.
- Spoiler documents: FotD-VENDORS.md and FotD-WALKTHROUGH.md.
- The greater basilisk's poison attack script now compiles.
- Several spell patches used the ability count of another spell.
- FotD's NPC files no longer get invalid script names.
- On BG:EE with Siege of Dragonspear and on EET, FotD no longer replaces SoD's NPC files.
- The Conjure Elemental scroll teaches the right spell.
- The tileset clean-up on uninstall belongs to the main component.
- 49 spelling mistakes.

## V2.00 Beta 4

- Halflings gain +1 to hit with darts, throwing daggers and throwing axes, in addition to their bonus with slings.
- Steal from the rich and give to yourself! Commoners, merchants, noblemen and others now have things worth nicking. Hopefully this should make the Pick Pockets skill useful for more than just stealing Algernon's Cloak.
- Optional tweaks:
  - Set XP cap to 400,000, or remove it completely.
  - Move Boo to an inventory slot.
  - Remove Edwin's amulet but keep the extra spells.
  - Make traps persistent until disarmed.
  - Make traps and locks more difficult (+5%, +10%, +15%, or +20%).
  - Disable movies.
- Race and class descriptions have been updated with the changes from FotD.
- The original Lay On Hands icon has been restored.
- Katana, Wakizashi and Ninjato now do piercing/slashing damage.
- Wakizashi and Ninjato have become more expensive due to their rarity in the western part of Faerûn.
- Ninjato speed factor has been reduced to 3 (was 4).
- Priest Spells:
- Cure Disease no longer cures Feeblemind. The casting time is 1 round (was 1).
- Zone of Sweet Air also belongs to the sphere of Elemental Air and druids have access to it. The casting time is 6 (was 3).
- Summon Insects lasts 1 round/level, doing 4 points of damage once per round. The save is vs. spell (unmodified). There is no casting failure. The casting time is 1 round (was 9).
- Call Woodland Beings lasts 2 rounds/level (was 3 turns). The casting time is 1 round (was 7). The spell will summon 1d4 dryads (was 1) with a 60% + 1%/level chance (was 100%). The dryads have 3 Charm Person spells only. If any of the party members are evil, each dryad gets a saving throw vs. spell (with a +4 bonus) to escape the call. The spell only works outdoors.
- Poison requires a succesful attack. If the save is failed, the target becomes incapacitated and dies in 1 turn. The casting time is 7 (was 4).
- Negative Plane Protection lasts 1 turn/level, but only protects against one energy level/strength drain. Druids no longer have access to it. As per the description, its school is abjuration (was alteration). The casting time is 1 round (was 3).
- Cause Serious Wounds lasts 1 round (was 2.5). It inflicts 2D8+1 damage (was 17).
- Cloak of Fear causes fear for 8 rounds (was 4) in a smaller area of effect. It affects all creatures, including allies. Druids no longer have access to it.
- True Seeing lasts 1 round/level (was 1 turn). It may be cast on other recipients now.
- Iron Skins is permanent until the skins have been removed. 1D6 + 1 per 2 levels attacks are blocked. It may be cast on other recipients now. The casting time is 1 (was 9).
- Magic Resistance lasts 1 round/level (was 3 + 1/level). It is now an abjuration spell (was alteration), and only affects the caster. Druids no longer have access to it.
- Cause Serious Wounds lasts 1 round (was 2.5). It inflicts 3D8+3 damage (was 27).
- Slay Living is now a ranged spell and does not require an attack roll. Only PC races are affected. The casting time is 1 round (was 1).
- Mass Cure no longer affects the caster. The casting speed is 1 round (was 5).
- Pixie Dust lasts 2 rounds/level (was 24 hours). It belongs to the Combat sphere, which means clerics gain access to it and druids lose access to it. It is now an alteration spell (was illusion/phantasm). Detect Invisibility does not work against Pixie Dust. The invisibility is reapplied once per round. The casting speed is 1 round (was 9).
- Insect Plague lasts 2 rounds/level (was 6 rounds). It belongs to the Animal sphere and can only be cast outdoors. All creatures in the area of effect receive 1 point of damage/round. Creatures with 2 or fewer HD automatically flee, while creatures with 3-4 HD must check morale or flee. The casting time is 1 round (was 5).
- Wizard Spells:
- Luck lasts 3 turns. It is now an alteration spell (was enchantment/charm). The casting time is 1 round (was 2). It provides a +1 bonus to all saving throws.
- Chaos Shield lasts 5 rounds + 2 rounds/level (was 5 rounds + 1 turn/5 levels).
- Glitterdust affects all creatures within the area of effect. The blindness lasts for three rounds. The dust fades after 2 rounds + 1 round/level and does not allow a saving throw. The dust prevents hiding in shadows and becoming invisible. The spell can now be dispelled and does not ignore magic resistance.
- Remove Magic has become Dispel Magic.
- Invisibility, 10' Radius has a casting time of 3 (was 9).
- Dire Charm lasts 2 rounds + 1 round/level (was 5 rounds). It now causes the target to go berserk, attacking anyone within sight.
- Protection from Fire lasts 2 rounds/level (was 1 turn/level).
- Protection from Cold lasts 2 rounds/level (was 1 turn/level).
- Hold Undead lasts 2 rounds + 1 round/level (was 2 rounds/level). The casting time is 5 (was 3). Undead with less than 3 HD do not get a saving throw vs. spell.
- Melf's Minute Meteors gain a +2 bonus to attack rolls (was +5). The meteors do 1d4 fire damage (was 1d4+3 piercing + 3 fire damage).
- Fire Shield (Blue) lasts 2 rounds + 1 round/level (was 3 rounds + 1 round/level). It now grants 50% fire resistance (was 50% cold resistance).
- Icestorm lasts 1 round (was 4 rounds). It does 3d10 points of damage (was 2d8).
- Stoneskin lasts for 24 hours (was 12 hours). It can be cast on any target now (was caster only). The number of skins is 1d4 + 1 per three levels (was 1 per two levels).
- Contagion reduces the target's attack rolls by 2. It no longer slows the target.
- Fire Shield (Red) lasts 2 rounds + 1 round/level (was 3 rounds + 1 round/level). It now grants 50% cold resistance (was 50% fire resistance).
- Spider Spawn summons 1 Hit Die of spiders per 2 levels of the caster. The spiders may have from 1+1 HD to 4+4 HD each.
- Wizard Eye has a casting time of 1 round (was 9).
- Spell Immunity lasts 1 turn/level (was 1 round/level). It may be cast on any target. The spell provides immunity to one specific spell of 4th level or less.
- Protection from Electricity lasts 5 rounds/level (was 1 turn/level). It provides 50% electricity resistance (was 100%).
- Lower Resistance lasts 1 turn + 1 round/level (was 1 round/level). It lowers the target's resistance by 16% + 1%/level (was 10% + 1%/level). The target's resistance works against the spell now but at 20% lower than normal. It can now be dispelled.
- Conjure Lesser Fire/Air/Earth Elemental have become one spell, Conjure Elemental. It lasts 5 rounds/level (was 1 turn + 1 round/level). The casting time is 1 round (was 9). The elemental is friendly but the caster must remain concentrated to prevent it from turning hostile. The caster may at any time choose to end the concentration, which will also be broken if the caster is damaged. After the second round there is a 2% chance per round that the elemental breaks free and turns hostile.
- Protection from Acid lasts 5 rounds/level (was 1 turn/level). The casting speed is 5 (was 6). It provides 50% resistance to acid damage (was 100%).
- Phantom Blade lasts 1 round/level (was 3 rounds + 1 round/level). The sword is considered +2 with regard to what it can hit, but gains no THAC0 or damage bonus (was +3 with bonuses). Versus undead it provides a +4 bonus to hit and does 4d4 damage (was +10 damage).
- Minor Spell Turning lasts 5 rounds/level (was 3 rounds/level). It turns 1d4 spell levels (was 4), and can turn spells of 1st-3rd level (was 1st-4th level). It may now be dispelled.
- Sunfire has a casting time of 5 (was 3). The maximum damage is 12d6 (was 15d6). It may now be cast at any point within range instead of being centered on the caster.
- Chromatic Orb is broken.
- Several merchants in Baldur's Gate crash the game.
- Sarevok's coronation does not begin (Tutu).
- New FotD swords use the same filenames as existing BG2 items (Tutu and BGT).
- Fuller gives no reward for getting the crossbow bolts.
- Some diseases are missing a portrait icon and a display string.
- All new spell scrolls use the generic scroll icon.
- Ramazith does not become hostile if attacked.
- The new party NPC CREs do not use the correct scripts and dialogues (Tutu).
- The Battle Horror helmet crashes the game (Tutu and BGT).
- At certain levels the party NPCs still have their old weapon proficiencies.
- All scrolls for the original spells have outdated descriptions and incorrect prices.
- Agannazar's Scorcher deals twice the intended damage.
- The new spells do not belong to any of the schools of magic.
- At certain levels, Ajantis still has access to the old versions of the paladin abilities.

## V2.00 Beta 3

- Poison: onset time implemented
- Lock and trap XP are awarded via XPBONUS.2DA instead of scripts Spears have become Long Spears
- Morning stars do blunt/piercing damage
- Halberds do piercing/slashing damage (for Tutu and BGT, BG:EE already corrects this)
- Gauntlets of Ogre Power, Gauntlets of Dexterity, Heavy Crossbow of Accuracy and Leather Armor +2 are back in the game in their original locations
- Incorrect damage type/amount: Ettercaps, Greater Basilisks and Wyverns Free Action/Ring of Free Action do not protect against Bands of Sirellyn Protection from Evil (wizard and priest) have incorrect descriptions Chromatic Orb does not progress beyond level 7
- Hobgoblins attack elves exclusively if present
- Summon Shadow does not use the sprite from BG2
- Spiritual Hammer crashes the game
- Death Dog's dying effect cannot be dispelled (it is now a fatal rotting disease, which can be cured with Cure Disease and the Elixir of Health)

## V2.00 Beta 2

- Gold donation in temples is no longer changed by FotD
- NPCLEVEL.2DA contains illegal references that crash the game at certain levels Curse displays incorrect string
- Creatures do not attack: Sirines, Dopplegangers, Iron Throne leaders in Candlekeep Creatures are stuck: Doomsayer
- "Talos' Gift" boots uses wrong portrait icon
- Sirines' Feblemind is missing a portrait icon
- Iron Mind uses wrong portrait icon
- Claw of Kazgaroth provides an AC penalty instead of bonus
- Ray of Fatigue uses wrong portrait icon
- Dispel Magic, both priest and wizard versions, does not dispel anything Viconia receives damage when she levels up instead of getting more magic resistance Fear's visual effect is not attached to the targets and is displayed regardless of the save Monster Summoning II summons way too many monsters
- Ring of Invulnerability is too cheap (it had no charges)
- Ice Island level 1 exit does not lead to level 2
- Ice Island level 2 graphics seem to be corrupted on EE
- Ghoul Lord's aura missing
- Chess Battle begins before all four elemental creatures are dead Wraith Spiders instantly kill their target
- Wraith Spiders are not immune to cold damage
- Aec'letec uses his abilities on the wrong targets
- Ice Island level 2 is completely missing from Tutu and Trilogy Some containers provide XP when forced open
- Jondalar's class is mage (should be fighter, needs MINHP1 item)
- Dreppin's dialogue does not check for racial armours
- Neira and Tarnesh use the wrong dialogue
- Branwen does not have her spiritual hammer ability
- Spider poison does the wrong amount of damage

## V2.00 Beta 1

- This release is almost a recreation of the mod, moving from overwriting files to patching through WeiDU. It also abandons support for the original version of Baldur's Gate in favour of support for Baldur's Gate Enhanced Edition, BG1Tutu and Baldur's Gate Trilogy. Naturally, it also contains a number of changes and lots of fixes, but more importantly, it represents a change of focus. When FotD was first released, it could be broken down into the following components: P&P-related Changes, New Content (also drawn from P&P), Improved AI and Echon's Arbitrary Changes. That last component mainly originated from my desire to renew the gameplay experience and discourage metagaming by relocating magical items and creatures, randomising treasure, and so on. Some changes, however, were simply based on personal preferences. During this update, I decided that while the first three components fit well together, the last one seems random and out of place. Consequently, most of these changes (especially related to areas) have been rolled back, and more of them are likely to follow. However, some of them will be reintroduced as optional components later on for those who would like to add more tweaks to their game.
- Low-quality items have been removed
- Racial shields have been removed
- For some creatures, such as the wyvern, not every attack is poisonous Spellcasters no longer lose dexterity bonuses to AC when casting spells (it was bugged)
- The random treasure system has been expanded and renewed
- No items or spells actually provide an AC bonus vs ranged weapons Fist of Stone does not prevent spellcasting
- Arrows of Dispelling now also remove spell items like Flame Blade, Chill Touch, etc.
- Scimitars bought from Taerum will no longer add a THAC0 penalty when attacking dwarves or gnomes Cult Enforcer is duplicated
- Basilisks no longer use their gaze attack when blinded
- Resist Fear & Remove Fear now prevent the panic portrait icon from displaying Sunscorch does not improve at 12th level
- It is now possible to help Gerde kill ankhegs again
- Most gnolls are missing the penalty to hit gnomes
- Blur's duration is 2 rounds too short
- Magic Missile now does 1D4+1 instead of 2D3 damage
- Strength of One always gives the bonus for str 19 if any party member has str 18 or above, and it also gives no bonus for str 16 Flame Blade now does +2 damage vs. undead
- Sanctuary always functions as if cast by a 9th-level priest
- Potion of Cold Resistance has incorrect portrait icon
- Zargal's weapon is not visible
- Jovial Juggler has incorrect room availability
- The new world map area is not visible
- General Store in BG North-East no longer identifies
- Resar uses no spells
- Minor Globe Of Invulnerability glow effect from Ring Of Invulnerability does not include weapon, shield and helmet Trackless Sea Island AI is not working correctly
- Priests in the Temple of Umberlee do not turn hostile when attacked General Store in Flaming Fist Area in Baldur's Gate identifies Three Old Kegs: only royal room should be available
- Helmet Of Defence provided a saving throw bonus twice
