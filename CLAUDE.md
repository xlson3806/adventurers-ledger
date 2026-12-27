# Adventurer's Ledger

A D&D 5e character sheet. If the user wants to install, run or publish it, follow SETUP-WITH-CLAUDE.md.

- The whole app is `index.html`. There is no build step, package manager or test suite.
- `spells.json`, `items.json` and `feats.json` are fetched when the user opens each picker. Formats are in DATA.md.
- `items.json` (2014) and `items-2024.json` load together. Items and feats follow the spell rule below: SRD text, or our own summaries marked `(summary)`.
- `spells.json` holds the 2014 spells. Entries with source `PHB` are SRD 5.1 text; those marked `(summary)` are short summaries in our own words. Never paste book text into it.
- `spells-2024.json` (2024 rules, `e` is `2024`) and `spells-homebrew.json` (`e` is `hb`) load with it, and the picker's source filter uses `e` and `b`. The same rule applies: only SRD or CC-BY text, or our own summaries. Keep the credits in README.md and the "About" boxes.
- `classes-homebrew.json` holds homebrew classes (ids start with `homebrew`, and must not change) and subclasses that are added to the built-in classes at startup. Subclass names must not change either, because characters store them.
- `classes.json` holds the built-in 2014 and 2024 classes from the SRD. It loads at startup; the ids start with `srd2014`, `srd2024` or `tce2014` and must not change, because characters link to them. The 12 core classes and the first subclass of each are SRD text; the Artificer and the other subclasses are short summaries in our own words. Never paste book text into it.
- A class feature with `choice` makes the level-up panel ask. `count` is the total picked by that level, and options come from the class's `lists` or the choice's own `options`. The picks are saved on the ability as `picks`. Never overwrite text a player wrote on their sheet.
- Points (ki, sorcery points, Channel Divinity and so on) are the uses of one ability. `linkOf()` finds what another ability spends from its text (`readCost()`), and `abMax()` and `abReset()` read a limit from the text when the box is empty. The player's choices win: `uses`, `reset`, `pool` (`"-"` means nothing), `poolCost` and `cdCost`. After changing the patterns, check the result for every class and subclass.
- `creatures.json` holds the creature list for the Allies page (which also has the party view): SRD creatures, plus our own summaries of summoned spirits and class companions, whose numbers use `{…}` formulas (see DATA.md). A card on a sheet (`state.creatures`) is a copy, so changing the list never changes a character.
- `dm.html` is the Dungeon Master's Grimoire, the DM screen: a separate page with its own storage (`dnd5e-dm-v1:*`, and `table` and `note_<id>` in the user's private space on Claude). Its styles, dice, dice table and monster card code are copies from `index.html`, so make fixes in both. It uses `creatures.json` and `music.json`. On Claude it is its own artifact, with `dm.html` published as `index.html`. Its quick rules are in our own words.
- `music.json` holds the scenes and YouTube links for the DM screen. Use official releases, check that each id works, and never add audio files. On Claude pages other sites' players are blocked, so songs are links there; elsewhere they play in `#muDock`.
- `guide.json` holds what the new character guide needs: class basics, species, backgrounds and gear packs. Gear names must match the item lists, and the same text rule applies.
- Party view: `party/<user id>` in the artifact `db` holds one short card per player (`partyCard()`), written only after they press Share. Never put the whole sheet there, and show its values as text only, because other people write them. It needs the `rules` in SETUP-WITH-CLAUDE.md, and stays hidden without `window.claude`.
- Multiclassing: `classId`, `subclassName` and `cls` are the first class. Other classes are in `state.multi` as `{id, name, sub, level}`, and `state.level` is the total. Use `classList()` for all of them.
- Active effects (`state.effects`, the list is `FX_LIST`) are copies with their numbers filled in. They never change stored values: read AC with `acNow()`, speed with `speedNow()`, and rolls through `saveMod()`, `skillMod()`, `spellAtk()`, `calcWeapon()` and `rollD20()`, which already include them. Using a spell or ability with the same name switches its effect on. Effects the player made (`own`) are only switched off, never removed.
- Damage types go through `damageTaken()`, which reads the player's resistance text. Condition texts are `COND_TEXT`, in our own words.
- Keep it light: lists on a hidden tab are drawn when the tab opens (`drawLater()`), and the pickers add rows as you scroll (`showInSteps()`). New long lists should do the same.
- `pdf.min.js` and `pdf.worker.min.js` are unmodified PDF.js. Don't edit them.
- Run it with `python -m http.server 8000`, never from `file://`.
- Characters live in localStorage, and also in the artifact `db` when published on Claude. Keep existing storage keys and field names working, or convert old data, so saved characters still load.
- Exports from the original project must keep importing with nothing lost. An export names its class but does not contain it, so `classOffer()` offers classes with the same name; it never links one by itself.
- `window.claude` features (`user`, `db`, `sample`, `downloads`) must stay optional, because they don't exist outside Claude artifacts.
- In a fork, push only to the user's own `origin`. Never push or open a pull request to `upstream` unless the user asks for that.
