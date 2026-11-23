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
