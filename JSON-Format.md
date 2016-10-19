# JSON Format

## Portals

- [Basic Stats](#basic-stats)
- [Player](#player)
- [Monster](#monster)
- [Alternates](#alternates)
- [Sample JSON Files Explanation](#sample-json-files-explanation)

## Basic Stats

These stats are very common and will be used everywhere, if they are shown in the following sections after this one, I will omit the explanations.

- `primary_stat`: Primary stat bonus. The primary and secondary stats are different for every job, it's one of STR, DEX, INT, LUK.
- `secondary_stat`: Secondary stat bonus.
- `all_stat_pct`: All stat percentage bonus.
- `primary_stat_pct`: Primary stat percentage bonus. Do not add all stat percentage to this one.
- `secondary_stat_pct`: Secondary stat percentage bonus. Do not add all stat percentage to this one.
- `attack`: Attack bonus.
- `attack_pct`: Attack percentage bonus.
- `damage_pct`: Damage percentage bonus.
- `boss_damage_pct`: Boss damage percentage bonus.
- `ignore_defense_pct`: Ignore defense percentage bonus. Sometimes called ignore PDR. If the equip has no this bonus stat, simply write `0`, but if there are multiple lines of potential, include them in an array, e.g. I have 3 lines of ignore DEF 30, 40, 40, write `[30, 40, 40]`, the order doesn't matter. The final ignore defense multiplication would be `(1-0.30)*(1-0.40)*(1-0.40)`.
- `ignore_resistance_pct`: Ignore elemental resistance percentage bonus. It's seldom used.
- `critical_rate`: Critical rate bonus.
- `min_critical_damage`: Min critical damage percentage bonus.
- `max_critical_damage`: Max critical damage percentage bonus.
- `final_damage_list`: Final damage percentage bonus list. If the equip has no this stat, simply ignore this field. If there are multiple final damage, include them in an array of arrays, e.g. according to the [formula](http://forum.gamer.com.tw/Co.php?bsn=07650&sn=5968748) in WZ file the final damage has 4 components `...*(1+pdr/mdr%)*(1+indiePMdR%)*(1+damage%)*(1+v/w/x/y/z%)`, if I have the skill [Rapid Fire](http://maplestory.wikia.com/wiki/Rapid_Fire), it gives me 300 `damage%` which is in the third parentheses in the final damage formula, write `[[], [], [300], []]`. If another skill also gives 200 `damage%`, write `[[], [], [300, 200], []]`. And if another skill gives 50 `pdr%`, write `[[50], [], [300, 200], []]`. The final damage multiplication would be `...*(1+0.50)*(1)*(1+3.00+2.00)*(1)`. If you find the description of the damage is either `damR%`, `indieDamR%`, add it to `damage_pct` instead; If the description is `bdR%`, add it to `boss_damage_pct` instead. (A little advanced, if you don't understand it, it's fine to add every damage to `damage_pct` or `boss_damage_pct` if the best equipment set doesn't use these parameters.)
- `final_damage_boost`: Final damage boost. It's seldom used.

## Player

The player JSON file contains everything about the player: abilities, equipment set, skill, and other things.

### Info (`info`)

This section is for displaying, it doesn't affect the calculation.

- `name`: Player name.
- `job`: Player job.
- `level`: Player level.

### Ability (`ability`)

#### Base (`base`)

- `primary_stat`: Base primary stat, the first value in the parentheses.
- `secondary_stat`: Base secondary stat, the first value in the parentheses.
- `critical_rate`: Base critical rate, 5% for everyone (Just write `5`, don't include "%" though).
- `min_critical_damage`: Base min critical damage, 20% for everyone (I'm not sure about this).
- `max_critical_damage`: Base max critical damage, 50% for everyone (I'm not sure about this).

#### Weapon (`weapon`)

- `multiplier`: Weapon multiplier, you can google this, it's different for every weapon type.
- `attack_speed`: Weapon attack speed, you can use battle statistics system to find out this value. It's a fixed value for some skills.

#### Inner Ability (`inner_ability`)

- `damage_conversion`: Damage conversion from other stats, sorry I'm not too sure about what it is, it's shown in the formula from StrategyWiki, so I just include this in case it's really used. If you are not sure too, just write `0`.

#### Character Card (`character_card`)

- `bonus_damage`: Bonus damage per level from character cards. I'm also not too sure whether if I use it correctly in the calculator. Write `0` if you are not sure what it is.

#### Hyper Stat (`hyper_stat`)

Refer to [Basic Stats](#basic-stats) section for more details.

#### Trait (`trait`)

- `ignore_defense_pct`: This one comes from ambition.
- `ignore_resistance_pct`: This one comes from insight.

### Equipment Size (`equipment_size`)

If your pendant has only 1 slot available, set `pendant` to `1`, otherwise, set to `2`. For example:

```
    "equipment_size": {
        "pendant": 1
    }
```

### Equipment (`equipment`)

The available equipment keywords are in the code, see `ITEM_KEYWORD`. Some equipment categories have more than 1 slot, see `MAX_EQUIP_SIZE` in the code, if the keyword appears in `MAX_EQUIP_SIZE`, it means there is more than 1 slot, e.g., ring, pendant, totem, cash_ring, pet, in this case, you need to include those multiple equips in an array. Otherwise, write an object directly. See the following examples:

Ring has 4 slots available, so include 4 distinct equips in an array:

```
"ring": [
    {
        "name": "Ring 1",
        ...
    },
    {
        "name": "Ring 2",
        ...
    },
    {
        "name": "Ring 3",
        ...
    },
    {
        "name": "Ring 4",
        ...
    }
]
```

Weapon has only 1 slot available, so write an equip directly:

```
"weapon": {
    "name": "Wooden Baseball Bat",
    ...
}
```

JSON Properties:

- `name`: Equipment name.
- `type`: (Only available in `clothes`) Either `top` or `overall`.
- `set`: The equip set name, e.g. `Boss Accessory Set`, `Root Abyss Set`, ..., if specifying, need to also specify the stats of the set in [Set Effect](#set-effect-set) section. Otherwise, omit this property or set the value to `null`.

You can safely omit some properties if they are zeroes or not used. For example, the properties in player file are fewer than in alternates file.

If the equip slot is empty, you can write an empty object or array, for example:

If I wear an overall so that the pants slot is not available, write an empty object:

```
"pants": {
}
```

If I don't have any pets, write an empty array (since pet has 3 slots available):

```
"pet": [
]
```

### Set Effect (`set`)

Write the set effects here. It's an object containing set names, for each set name, write the number of equips you wear and the according set effect. For example, the following "Superior Gollux Set" gives you 35 attack bonus when you wear 3 superior Gollux equips.

```
"Superior Gollux Set": {
    "2": {
        "primary_stat": 20,
        "secondary_stat": 20
    },
    "3": {
        "attack": 35
    },
    "4": {
        "boss_damage_pct": 30,
        "ignore_defense_pct": [30]
    }
}
```

### Skill (`skill`)

- `mastery`: It can be increased by some skills. If you don't know how to calculate it, don't worry, just divide the max shown damage by min shown damage and write the approximate result in percentage, e.g. `85`, usually the result is multiple of 5 when you have all the skills maximized.
- `maple_warrior`: The stat percentage bonus given by maple warrior skill in percentage, e.g. `15` when you get the skill level to 30.
- `active_damage_pct`: The active skill damage in percentage. Choose the skill you mostly use against a monster, and see the skill description to know how many damage percentage it deals. Some additional skills may give bonus damage percentage to your active skill.
- `active_attack_count`: How many strikes a single active skill can make, i.e., how many lines of number displayed when you attack a monster by pressing the skill once. If it's not a fixed number, write the average value.
- `blessing`: The stats given by either "Blessing of the Fairy" or "Empress's Blessing" skill, choose the one with higher stats.
- `alliance_will`: The stats given by "Will of the Alliance" skill.
- `link`: The stats given by link skills.
- `permanent`: The permanent stats given by other skills.
- `buff`: The stats given by buff skills, you may want to include those skills which have higher duration and are more common, not the sporadic ones.

### Miscellaneous (`misc`)

- `ammunition`: The stats given by ammunition, e.g. arrow, bullet, throwing star.
- `title`: The stats given by title.
- `monster_familiar`: The stats given by monster familiar.
- `bits`: The stats given by bits.

## Monster

The monster JSON file describes the target monster for simulating player attacking a monster.

- `type`: Either `normal`, `boss`.
- `name`: The name of the monster, it doesn't affect calculation.
- `ability.hp`: Monster HP. Search online to find out.
- `ability.defense`: Monster defense. Sometimes called PDR. Search online to find out.
- `ability.resistance`: Monster resistance. If you are not sure about what it is, write `0`.

## Alternates

The alternates JSON file contains all the alternate equipment. The program will try every combination of equips.

### Info (`info`)

This section is for displaying, it doesn't affect the calculation.

- `description`: Write neat description about this file.

### Equipment Alternates (`equipment_alternates`)

It is different from the player file `equipment`, for every equipment category, include an array of alternate equipment. There is no limitation of how many equipment you can include, e.g. if the equipment has 4 slots available, you can include any number of alternate equipment, including 0. For example, the following two alternate equipment are both valid:

```
"ring": [
    {
        "name": "Ring 1",
        ...
    }
]
```

```
"ring": [
    {
        "name": "Ring 1",
        ...
    },
    {
        "name": "Ring 2",
        ...
    },
    {
        "name": "Ring 3",
        ...
    },
    {
        "name": "Ring 4",
        ...
    },
    {
        "name": "Ring 5",
        ...
    }
]
```

If there are any overall equips, you must include an empty object in `pants`, otherwise some equipment combinations would be invalid and dropped, which might lead to incorrect results. In the following example, there is one overall equip in `clothes`, so add an empty object in `pants`:

```
"clothes": [
    {
        "name": "AbsoLab Knight Suit",
        "type": "overall",
        ...
    },
    {
        "name": "Eagle Eye Warrior Armor",
        "type": "top",
        ...
    },
    ...
],
"pants": [
    {
        "name": "Trixter Warrior Pants",
        ...
    },
    ...
    {
    }
]
```

If you want to include equipment which can be equipped many, simply add them in the array, otherwise only include one, the program won't filter out duplicate equipment.

JSON Properties:

- `name`: Equipment name.
- `type`: (Only available in `clothes`) Either `top` or `overall`.
- `category`: Either `weapon`, `armor`, `accessory`, if the equipment doesn't belong to either one, write `accessory`, e.g. heart doesn't have a category.
- `superior`: Whether or not the equip is superior, e.g. `true` for Tyrant equips, `false` for other equips.
- `required_level`: Required level to equip.
- `set`: The equip set name, e.g. `Boss Accessory Set`, `Root Abyss Set`, ..., if specifying, need to also specify the stats of the set in [Set Effect](#set-effect-set-1) section. Otherwise, omit this property or set the value to `null`.
- `upgrades_available`: The number of upgrades available, i.e. how many scrolls can you used on it. Used for checking if the number of upgrades used are valid.
- `enchants_available`: The number of enchants available, i.e. the number of stars displayed on top of the equip window. Used for checking if the number of enchants used are valid.
- `scroll_available`: The scroll name used for upgrading, if specifying, need to also specify the stats in [Scroll](#scroll-scroll) section. Otherwise, omit this property or set the value to `null`.
- `upgrades_use`: The number of upgrades used, cannot be larger than `upgrades_available`.
- `enchants_use`: The number of enchants used, cannot be larger than `enchants_available`.

#### Set Effect (`set`)

Same as [player set effect](#set-effect-set).

#### Scroll (`scroll`)

Write the scroll bonus stats here. It's an object containing scroll names, for each scroll name, write the bonus stat it gives. For example, in the following example, "Scroll for Gloves for ATT 100%" gives attack bonus 1:

```
"Scroll for Gloves for ATT 100%": {
    "attack": 1
}
```

## Sample JSON Files Explanation

### The File to Be Calculated (`alternates.json`)

Same as `alternates_high_stars.json`.

### Small Changes (`alternates_changes.json`)

This file contains the the equips you may want to replace, set the variable `remove_orig_equips` to `False` in the code, indicating that it doesn't remove the original equips, the results will be what equips would be replaced with the new ones.

### High Stars (`alternates_high_stars.json`)

This files contains the possible best equips. For potentials:

- Normal equips: 30% primary stat.
- Weapons: 13% (151up), 12% (71up) attack, 40% boss damage, 40% ignore DEF.
- Gloves: 16% (151up), 15% (71up) min and max critical damage.
- Emblems: 12% attack, 40% ignore DEF, 40% ignore DEF.
- Sub weapons: 12% attack, 40% boss damage, 40% ignore DEF.

No additional potentials. Use the best scrolls. Non-superior equips enchanted to 20 stars. Superior equips enchanted to 10 stars. Apply 1 hammers.

### Low Stars (`alternates_low_stars.json`)

This files contains the possible best equips. For potentials:

- Normal equips: 30% primary stat.
- Weapons: 13% (151up), 12% (71up) attack, 40% boss damage, 40% ignore DEF.
- Gloves: 16% (151up), 15% (71up) min and max critical damage.
- Emblems: 12% attack, 40% ignore DEF, 40% ignore DEF.
- Sub weapons: 12% attack, 40% boss damage, 40% ignore DEF.

No additional potentials. Use the best scrolls. Non-superior equips enchanted to 11 stars. Superior equips enchanted to 7 stars. Apply 1 hammers.

### No Potentials (`alternates_no_potentials.json`)

The template of `alternates_low_stars.json`, `alternates_high_stars.json`, and `alternates_ultimate.json`, the equips in this file don't have any potentials.

### No Potentials Lite (`alternates_small.json`)

Simplified version of `alternates_no_potentials.json`, reduce the number of equips, for debugging.

### Highest Stars and Ultimate (`alternates_ultimate.json`)

- Normal equips: 39% (151up), 36% (71up) primary stat.
- Weapons: 13% (151up), 12% (71up) attack, 40% boss damage, 40% ignore DEF.
- Gloves: 16% (151up), 15% (71up) min and max critical damage, 13% (151up), 12% (71up) primary stat.
- Emblems: 12% attack, 40% ignore DEF, 40% ignore DEF.
- Sub weapons: 12% attack, 40% boss damage, 40% ignore DEF.

No additional potentials. Use the best scrolls. Non-superior equips enchanted to 25 stars. Superior equips enchanted to 15 stars. Apply 6 hammers.

---

If there is anything missing or changed in the future, you can add things in JSON file and modify `ITEM_KEYWORD`, `MAX_EQUIP_SIZE`, `STAT_KEYWORDS` in the code.
