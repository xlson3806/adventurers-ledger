# Data file formats

Each file is one JSON array of objects. `[]` is valid and means "no entries". Use plain text in every string, with `\n` for line breaks.

If your repo or page is public, only add text you're allowed to share: your own homebrew, or openly licensed rules such as the D&D System Reference Document (check its license and include the attribution it asks for).

## spells.json

Every field is required except `co`, `a` and `e`. `spells-2024.json` and `spells-homebrew.json` use the same format.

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
| `co` | Classes that only get it from an optional rule | `["Bard"]` |
| `a` | Another name, also used by the search | `"Bigby's Hand"` |
| `b` | Source, shown in the source filter. End it with ` (summary)` if the text is a summary | `"Homebrew"` |
| `e` | Rules: `"2024"`, or `"hb"` for homebrew. Leave it out for 2014 | `"hb"` |
| `x` | Description | `"A dart of light..."` |

Start the part about higher slots with `At higher levels:`, and word it like "The damage increases by 1d6 for each slot level above 1st." so the Upcast buttons can show the result.

```json
[{"n":"Spark Dart","l":1,"s":"Evocation","t":"1 action","r":"60 feet","c":"V, S","d":"Instantaneous","k":false,"ri":false,"cl":["Sorcerer","Wizard"],"b":"Homebrew","x":"A dart of light strikes one creature you can see."}]
```

## items.json

`items-2024.json` uses the same format.

`n`, `b` and `t` are required. Leave out any other field that doesn't apply.

| Field | Meaning | Example |
|---|---|---|
| `n` | Name | `"Ember Knife"` |
| `b` | Source | `"Homebrew"` |
| `e` | Rules: `"2024"`, or `"hb"` for homebrew. Leave it out for 2014 | `"2024"` |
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

## creatures.json

`creatures-homebrew.json` uses the same format, with `e` set to `"hb"`. Only the DM screen loads it.

| Field | Meaning | Example |
|---|---|---|
| `n` | Name | `"Wolf"` |
| `b`, `e` | Source and rules, as for items | `"Homebrew"` |
| `z`, `y` | Size and type | `"Medium"`, `"Beast"` |
| `cr` | Challenge rating as a number. Leave it out for spirits and companions | `0.25` |
| `ac`, `hp` | Armor class and hit points: a number or a formula | `13`, `"{30+5L-10}"` |
| `sp`, `se`, `sk`, `l` | Speed, senses, skills, languages | `"40 ft"` |
| `s` | The six ability scores, Strength first | `[12,15,12,3,12,6]` |
| `sv` | Saving throws that differ from the ability modifier | `{"dex":4}` |
| `rs`, `im`, `vu`, `ci` | Resistances, immunities, vulnerabilities, conditions it can't have | `"cold"` |
| `t` | Traits: `[name, text]` | `[["Keen Smell","..."]]` |
| `a` | Actions: `[name, text]`, and `"Bonus action"`, `"Reaction"` or `"Legendary"` if it isn't an action | `[["Bite","+4 to hit, reach 5 ft. Hit: 1d6 + 2 piercing damage."]]` |
| `lv`, `fr`, `cl` | Lowest spell slot, the spell or subclass it comes from, and the class whose level counts | `2`, `"Summon Beast"`, `"Ranger"` |

Formulas go in `{}` and add up whole numbers and these names: `L` slot level, `CL` class level, `PB` proficiency bonus, `SA` spell attack bonus, `DC` spell save DC, `MOD` spellcasting modifier. `{L/2}` rounds down.

## feats.json

`n`, `b` and `x` are required.

| Field | Meaning | Example |
|---|---|---|
| `n` | Name | `"Steady Hands"` |
| `b` | Source | `"Homebrew"` |
| `x` | Description | `"You gain..."` |
| `e` | Rules: `"2024"`, or `"hb"` for homebrew. Leave it out for 2014 | `"2024"` |
| `c` | Category | `"General"` |
| `p` | Prerequisite | `"Level 4+"` |
| `a` | Ability increase | `"+1 Dex"` |
| `rep` | `1` if it can be taken more than once | `1` |

A feat without `e` whose source is listed in `FEAT_2024` in `index.html` also counts as 2024.

## guide.json

What the new character guide needs. It has four parts:

- `classes`: by class name. `sv` saves, `sk` skill ids to pick from (empty means any) and `sn` how many, `ar` / `wp` / `tl` armor, weapon and tool proficiencies, `pri` the main abilities, and `gear` for each edition. `ar24`, `wp24` and `sk24` replace the value in the 2024 rules.
- `species`: `n` name, `b` source, `e` `"2024"` for the 2024 rules, `z` size (a list means a choice), `sp` speed, `asi` ability increases, `pick` `[how many scores, by how much]`, `sk` skills, `skn` skills to pick (from `skf` if given), `lang` and `ln` languages, `feat`, `hp` extra hit points at level 1, `res` resistances, `t` traits as `[name, text]`, and `ch` a choice such as a lineage.
- `backgrounds`: `n`, `b`, `e`, `sk`, `tl`, `ln`, `gear`, plus `ft` (2014 feature) or `ab` and `feat` (2024).
- `packs`: what is inside each gear pack.

`gear` is a list of choices, and each choice is a list of options such as `"2 Handaxe + ?martial + 15 GP"`. A `?` asks for a weapon of that kind. Names must match `items.json` or `items-2024.json`; a name that doesn't match is added as a plain item.

## music.json

Songs for the DM screen.

- `scenes`: `id`, `n` name, `d` one-line description. They are shown in this order.
- `songs`: `n` name, `v` the YouTube video id (the 11 characters after `v=`), `t` length, `a` album, `w` the world it is from (leave it out for World of Warcraft), `s` list of scene ids.

## generators.json

Word lists for the Ideas page of the DM screen. All of it is original.

- `gens`: `id`, `n` name, `many` how many results at once, and `opts` as `[name, template]`. The first line of a result is its title.
- `lists`: the word lists.

In both, `{list}` picks from a list, `{2d6}` or `{4d6*10}` rolls dice, and `{magic:uncommon,rare}` picks a magic item of one of those rarities.

`people` holds the parts of quick characters. In `classes`: `p` ability scores with the best first, `hd` hit die, `sv` saves, `sk` skills, `ac` rows of `[from level, base, highest Dexterity bonus, name]` (`acp` adds another ability), `w` weapons, `n` attacks by level, `f` features as `[from level, name, text, kind]`, and `cast` (`t` is `full`, `half` or `pact`; `s` lists spells by level, with names as in `spells.json`). In `species`: `g` picks the name lists, `t` the traits. `{name}` in a text is a number from `buildChar()` in `dm.html`. Texts are short and in our own words.

## classes-homebrew.json

An object with two lists. The page works without this file.

- `classes`: whole classes in the same format as `classes.json`, with `edition` set to `"homebrew"` and an `id` that starts with `homebrew`.
- `subclasses`: subclasses to add to built-in classes. Each has `name`, `by` (who made it), `adds` (ids of the classes that get it), `features` and, if its features ask for a choice, `lists`. A feature is the same as in `classes.json`, plus `level`, and `level24` if the 2024 classes get it at another level.
- Costs need no field. The app reads them from the text: "spend 2 ki", "expend a use of your Wild Shape", "spend a die to use it again". The points come from the feature with that name, or whose text says "you have 4 sorcery points", and it needs a number in `uses`. A limit such as "Uses: Wisdom modifier per long rest" is read from the text too.
- If the text can't say it that way, a feature can have `pool`: the name of the feature whose uses it spends. The player can change it on the ability under "Also spends".
