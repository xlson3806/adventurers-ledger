# Adventurer's Ledger

A D&D 5e character sheet that runs in the browser: character, combat, spells, inventory, feats, a journal, custom classes and a dice roller. Plain HTML, CSS and JavaScript, with no build step.

Fork it and make it yours. Changes in a fork never affect this repo.

## Set it up

**With Claude:** give Claude [SETUP-WITH-CLAUDE.md](SETUP-WITH-CLAUDE.md) and it will walk you through everything.

**By hand:** fork and clone the repo, then run this in the folder and open http://localhost:8000:

```
python -m http.server 8000
```

Opening `index.html` by double-clicking won't fully work, because browsers block it from loading its other files.

## Spells, items and feats

`spells.json` has 523 spells for the 2014 rules, each with the classes that can use it. 319 have the full text of the free rules (SRD 5.1, credited below). The other 204, from the Player's Handbook, Xanathar's, Tasha's and other books, are short unofficial summaries written for this project, not text from the books. They are marked "summary". The free rules text was reformatted for this page, and some class lists were corrected.

`spells-2024.json` has 459 spells for the 2024 rules: 339 with the free rules text (SRD 5.2.1, credited below) and 120 short unofficial summaries. `spells-homebrew.json` has 210 homebrew spells. 24, with source "Homebrew", were written for this project. 180 are from [Spells That Don't Suck](https://www.somanyrobots.com/s/Spells-That-Dont-Suck-compressed.pdf) by Omega Ankh and somanyrobots, which includes spells from Kibbles' Casting Compendium by KibblesTasty Homebrew LLC (https://www.kthomebrew.com/krd). Both are licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode) and were reformatted here. The other 6 are short summaries of spells from The Hunt by Ceadeus on World Anvil. The last filter in the spell list picks where the spells come from.

`items.json` (583 items for the 2014 rules) and `items-2024.json` (495 for 2024) hold the gear and magic items of the free rules (SRD 5.1 and 5.2.1, credited below), plus short unofficial summaries of popular items from other books. `feats.json` has 150 feats: 18 from the free rules, the rest summaries. The text was reformatted for this page. To add your own, use the format in [DATA.md](DATA.md).

`creatures.json` has 722 creatures for the Allies page: 656 from the free rules, and 66 short unofficial summaries of summoned spirits and class companions. `creatures-homebrew.json` has 41 homebrew monsters for the DM screen, written for this project.

`guide.json` has the species, backgrounds and starting gear for the new character guide. The free rules credited below cover the class basics, most species and five backgrounds. The rest are short unofficial summaries.

## Classes

`dm.html` is the Dungeon Master's Grimoire, a DM screen in the same style: an initiative tracker, prepared encounters with a difficulty estimate, a builder that picks monsters to fit your party, monsters and your own homebrew ones (Claude can read a stat block for you), quick characters as allies or foes, spell lookup, name and loot generators, a player view for a second screen, music by scene, quick rules, dice, private notes and a backup file. Open it next to the character sheet, for example at `http://localhost:8000/dm.html`.

`music.json` has 356 songs from fantasy games, films and series, such as World of Warcraft, The Elder Scrolls, The Witcher, The Lord of the Rings and Baldur's Gate 3, sorted by scene for the DM screen. It holds only names and links to the official releases on YouTube. The music belongs to its composers, studios and labels, and this project is not affiliated with them.

`classes.json` has all 12 core classes from the 2014 and 2024 rules, with the Player's Handbook subclasses. The 2014 list also has the Artificer and the subclasses from Xanathar's Guide to Everything and Tasha's Cauldron of Everything. The 12 core classes and one subclass each come from the free rules credited below. The Artificer and the other subclasses are short unofficial summaries written for this project, not text from the books. The free rules text was reformatted for this page, and action types, uses and recharges were added.

`classes-homebrew.json` adds two homebrew classes and one homebrew subclass for each core class, all shortened and reworded. Blood Hunter, Gunslinger, Path of the Juggernaut, Blood Domain, Runechild and Way of the Cerulean Spirit are by Matt Mercer. Warlord is based on Warlord v1.5 by KibblesTasty Homebrew LLC (https://www.kthomebrew.com/krd, [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode)). The other subclasses are from Tome of Heroes by Kobold Press.

This work includes material taken from the System Reference Document 5.1 ("SRD 5.1") by Wizards of the Coast LLC and available at https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed under the Creative Commons Attribution 4.0 International License available at https://creativecommons.org/licenses/by/4.0/legalcode.

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode.

## Where characters are saved

- **On a normal website or localhost:** in that browser only. Use Export to back up.
- **Published as a Claude artifact:** in the viewer's own private storage when signed in. The party view shares a short card (name, class, level, HP, AC, conditions, concentration) with people invited to the page, and only after you press Share.

## License

The code is under the [MIT license](LICENSE). `pdf.min.js` and `pdf.worker.min.js` are [PDF.js](https://github.com/mozilla/pdf.js) 6.5.438 by Mozilla, under [Apache 2.0](LICENSE-pdfjs.txt).

This is an unofficial fan project, not affiliated with or endorsed by Wizards of the Coast.
