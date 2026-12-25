# Adventurer's Ledger

A D&D 5e character sheet that runs in the browser: character, combat, spells, inventory, feats, a journal and custom classes. Plain HTML, CSS and JavaScript, with no build step.

Fork it and make it yours. Changes in a fork never affect this repo.

## Set it up

**With Claude:** give Claude [SETUP-WITH-CLAUDE.md](SETUP-WITH-CLAUDE.md) and it will walk you through everything.

**By hand:** fork and clone the repo, then run this in the folder and open http://localhost:8000:

```
python -m http.server 8000
```

Opening `index.html` by double-clicking won't fully work, because browsers block it from loading its other files.

## Spells, items and feats

`spells.json`, `items.json` and `feats.json` are empty on purpose, since the text of the D&D books can't be relicensed here. You can always type entries in by hand. To make the built-in search work, fill the files using the format in [DATA.md](DATA.md).

## Where characters are saved

- **On a normal website or localhost:** in that browser only. Use Export to back up.
- **Published as a Claude artifact:** in the viewer's own private storage when signed in.

## License

The code is under the [MIT license](LICENSE). `pdf.min.js` and `pdf.worker.min.js` are [PDF.js](https://github.com/mozilla/pdf.js) 6.5.438 by Mozilla, under [Apache 2.0](LICENSE-pdfjs.txt).

This is an unofficial fan project, not affiliated with or endorsed by Wizards of the Coast.
