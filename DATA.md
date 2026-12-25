# Data file formats

Each file is one JSON array of objects. `[]` is valid and means "no entries". Use plain text in every string, with `\n` for line breaks.

If your repo or page is public, only add text you're allowed to share: your own homebrew, or openly licensed rules such as the D&D System Reference Document (check its license and include the attribution it asks for).

## spells.json

Every field is required.

| Field | Meaning | Example |
|---|---|---|
| `n` | Name | `"Spark Dart"` |
| `l` | Level as a number, 0 for cantrips | `1` |
| `s` | School | `"Evocation"` |
| `t` | Casting time | `"1 action"` |
| `r` | Range | `"60 feet"` |
| `c` | Components | `"V, S"` |
| `d` | Duration | `"Instantaneous"` |
| `k` | Concentration | `false` |
| `ri` | Ritual | `false` |
| `cl` | Classes, always an array | `["Sorcerer", "Wizard"]` |
| `b` | Source | `"Homebrew"` |
| `x` | Description | `"A dart of light..."` |

```json
[{"n":"Spark Dart","l":1,"s":"Evocation","t":"1 action","r":"60 feet","c":"V, S","d":"Instantaneous","k":false,"ri":false,"cl":["Sorcerer","Wizard"],"b":"Homebrew","x":"A dart of light strikes one creature you can see."}]
```

## items.json

`n`, `b` and `t` are required. Leave out any other field that doesn't apply.

| Field | Meaning | Example |
|---|---|---|
| `n` | Name | `"Ember Knife"` |
| `b` | Source | `"Homebrew"` |
| `t` | Type, one of the values in `ITEM_TYPES` in `index.html` | `"Weapon"` |
| `r` | Rarity in lowercase, one of the values in `RARITIES` in `index.html` | `"uncommon"` |
| `at` | Attunement: `1`, or text that follows "Requires attunement" | `"by a wizard"` |
| `m` | `1` if magic | `1` |
| `w` | Weight in pounds | `1` |
| `v` | Value in gp | `50` |
| `ac` | Armor class | `14` |
| `wd` | Weapon stats: `d` dice, `t` damage type, `p` properties, `fin` finesse, `rg` ranged, `b` magic bonus | see below |
| `x` | Description | `"The blade glows."` |

```json
[{"n":"Ember Knife","b":"Homebrew","t":"Weapon","r":"uncommon","m":1,"w":1,"v":50,"wd":{"d":"1d4","t":"piercing","p":"Finesse, Light","fin":true,"rg":false,"b":1},"x":"The blade glows faintly."}]
```

An item can also have `vr`, which makes it a template applied to a base weapon or armor. See `variantBases` and `variantItem` in `index.html`.

## feats.json

`n`, `b` and `x` are required.

| Field | Meaning | Example |
|---|---|---|
| `n` | Name | `"Steady Hands"` |
| `b` | Source | `"Homebrew"` |
| `x` | Description | `"You gain..."` |
| `c` | Category | `"General"` |
| `p` | Prerequisite | `"Level 4+"` |
| `a` | Ability increase | `"+1 Dex"` |
| `rep` | `1` if it can be taken more than once | `1` |

The edition filter treats feats whose source is listed in `FEAT_2024` in `index.html` as 2024, and all others as 2014.
