# JSON 格式

## 傳送門

- [基礎數值](#基礎數值)
- [玩家](#玩家-player)
- [怪物](#怪物-monster)
- [替換裝備](#替換裝備-alternates)
- [中英對照表](#中英對照表)

## 基礎數值

這些數值將會被常常使用，如果出現在接下來的章節中，將會省略說明。

- `primary_stat`: 增加的主屬。 每個職業都有不同主屬和副屬，會是力量(STR)、敏捷(DEX)、智力(INT)、幸運(LUK)其中任何一個。
- `secondary_stat`: 增加的副屬。
- `attack`: 增加的攻擊力。
- `attack_pct`: 增加的攻擊力%。
- `damage_pct`: 增加的傷害%。
- `boss_damage_pct`: 增加的BOSS傷害%。
- `ignore_defense_pct`: 增加的無視防禦%。如果裝備沒有這個數值，直接寫 `0`，但如果有多行的數值，將他們包含在一個陣列裡，例如我有 3 個無視防禦 30, 40, 40，寫 `[30, 40, 40]`，其中順序沒有關係。
- `critical_rate`: 增加的爆擊率。
- `min_critical_damage`: 增加的最小爆擊傷害。
- `max_critical_damage`: 增加的最大爆擊傷害。

## 玩家 (player)

玩家 JSON 檔案包含了玩家的各式資訊: 能力值、裝備、技能等。

### 描述資訊 (`info`)

這塊區域只是為了顯示，不會影響計算。

- `name`: 玩家名稱。
- `job`: 玩家職業。
- `level`: 玩家等級。

### 能力值 (`ability`)

#### 能力值 (`base`)

- `primary_stat`: 基礎主屬，括號內第一個數值。
- `secondary_stat`: 基礎副屬，括號內第一個數值。
- `critical_rate`: 基礎爆擊率，每個人一開始 5% (直接寫 `5`，不要包含 "%")。
- `min_critical_damage`: 基礎最小爆擊傷害，每個人一開始 20% (我不太確定)。
- `max_critical_damage`: 基礎最大爆擊傷害，每個人一開始 50% (我不太確定)。

#### 武器 (`weapon`)

- `multiplier`: 武器參數，可以 google 找找看，每個武器類型都有不同的數值。
- `attack_speed`: 武器攻擊速度，你可以用戰鬥分析系統找出這個數值。有些技能會有固定的攻擊速度。

#### 內在潛能 (`inner_ability`)

- `damage_conversion`: 從其他屬性的傷害轉換，抱歉我不太確定這個是什麼，他出現在 StrategyWiki 的公式上，所以我就把他包含進來了以免真的有用。如果你不太確定，直接寫 `0`。

#### 角色卡 (`character_card`)

- `bonus_damage`: 增加的每等級追加傷害。我也不太確定我是否使用正確。寫 `0` 如果你也不太確定。

#### 極限屬性 (`hyper_stat`)

參考 [基礎數值](#基礎數值)。

#### 性向 (`trait`)

- `ignore_defense_pct`: 無視防禦%，從領導力而來。
- `ignore_resistance_pct`: 屬性耐性無視%，從洞察力而來。

### 裝備欄大小 (`equipment_size`)

如果你的墜飾欄只有一個可以使用，設定 `pendant` 為 `1`，反之設定成 `2`，例如:

```
    "equipment_size": {
        "pendant": 1
    }
```

### 裝備 (`equipment`)

可用的裝備關鍵字在程式碼中，詳看 `ITEM_KEYWORD`。某些裝備分類有超過兩個以上的可使用欄位，詳看 `MAX_EQUIP_SIZE`，如果關鍵字出現在 `MAX_EQUIP_SIZE`，代表有兩個以上的可用欄位，例如戒指、墜飾、圖騰、現金戒指、寵物，如果是這些裝備分類，你需要將多個裝備包含在一個陣列裡面，反之則直接寫一個物件。看以下的範例:

戒指有 4 個可用的欄位，所以將 4 個不同的戒指包含在一個陣列:

```
"ring": [
    {
        "name": "戒指 1",
        ...
    },
    {
        "name": "戒指 2",
        ...
    },
    {
        "name": "戒指 3",
        ...
    },
    {
        "name": "戒指 4",
        ...
    }
]
```

武器只有一個可用欄位，所以直接寫一個裝備:

```
"weapon": {
    "name": "木球棍,
    ...
}
```

JSON 關鍵字:

- `name`: 裝備名稱。
- `set`: 裝備套裝效果，例如 `首領飾品組`, `根源深淵組`, ..., 如果有指定，必須也要在[套裝效果](#套裝效果-set)指定套裝效果的能力值。反之，可以忽略這個關鍵字或是將數值設成 `null`。
- `type`: (只有在 `clothes` 出現) `top` (上衣) 或 `overall` (套服).

如果一些數值是 0 或是沒有用到，你可以安全地忽略他們。例如說，玩家 (player) 檔案中的關鍵字就比替換裝備 (alternates) 中來的少。

如果一個裝備欄是空的，你可以寫一個空物件或空陣列，例如:

如果我穿了一個套服導致褲子的欄位無法使用，在褲子關鍵字寫一個空物件:

```
"pants": {
}
```

如果我沒有任何寵物，在寵物關鍵字寫一個空陣列 (因為寵物有 3 個可用欄位):

```
"pet": [
]
```

### 套裝效果 (`set`)

這是一個物件包含著多個套裝效果名稱，每個套裝效果名稱內，寫穿幾件裝備會達到什麼對應的效果。例如，以下的 "優良巨木靈組" 當你穿三件頂級培羅德裝備會給予 35 的增加攻擊力。

```
"優良巨木靈組": {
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

### 技能 (`skill`)

- `mastery`: 熟練度，可以透過某些技能增加。如果你不確定怎麼計算也別擔心，將最大表功除以最小表功得到一個差不多的數值，例如 `85`，通常來說當技能都點滿時這個數值是 5 的倍數。
- `maple_warrior`: 楓葉祝福技能增加的全屬%，例如 30 等的楓葉祝福會給予 `15` 的主屬%。
- `active_damage_pct`: 主動攻擊技能傷害%。選擇你最常用的打怪技能，並且看技能描述可以知道技能給予多少傷害%。有些其他技能也會再增加傷害%。
- `active_attack_count`: 每一個攻擊的傷害次數，即是施放一次攻擊會顯示多少行傷害數字。如果數字不固定，寫平均的數字。
- `blessing`: "精靈的祝福" 或 "女皇的祝福" 技能給予的能力值，選擇能力值高的那一個。
- `alliance_will` "聯盟的意志" 技能給予的能力值.
- `link`: 連結技能給予的能力值。
- `permanent`: 其他技能增加的永久能力值。
- `buff`: 有時效的技能(BUFF)給予的能力值，通常你會想選擇時效較久的、常見的技能，不要選偶發的技能。

### 其他 (`misc`)

- `ammunition`: 彈藥給宇的能力值，例如箭、子彈、標。
- `title`: 稱號給宇的能力值。
- `monster_familiar`: 萌獸給予的能力值。
- `bits`: 拼圖給予的能力值。

## 怪物 (monster)

- `type`: 屬性，`normal` (一般怪物) 或 `boss` (BOSS怪物)。
- `ability.hp`: 怪物血量。上網找資料查出。
- `ability.defense`: 怪物物理減傷。上網找資料查出。
- `ability.resistance`: 怪物抵抗，如果你不確定這是什麼，寫 `0`。

## 替換裝備 (alternates)

The alternates JSON file contains everything about alternate equipment.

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

Properties:

- `name`: Equipment name.
- `type`: (Only available in `clothes`) Either `top` or `overall`.
- `category`: Either `weapon`, `armor`, `accessory`, if you don't know what it is, write `accessory`, e.g. heart.
- `superior`: Whether or not the equip is superior, e.g. `true` for Tyrant equips.
- `required_level`: Required level to equip.
- `set`: The equip set name, e.g. `Boss Accessory Set`, `Root Abyss Set`, ..., if specifying, need to also specify the stats of the set. Otherwise, omit this property or set the value to `null`.
- `upgrades_available`: The number of upgrades available, i.e. how many scrolls can you used on it. Used for checking if the number of upgrades used are valid.
- `enchants_available`: The number of enchants available, i.e. the number of stars displayed on top of the equip window. Used for checking if the number of enchants used are valid.
- `scroll_available`: The scroll name used for upgrading, if specifying, need to also specify the stats of the scroll.
- `upgrades_use`: The number of upgrades used, cannot be larger than `upgrades_available`.
- `enchants_use`: The number of enchants used, cannot be larger than `enchants_available`.

#### Set Effect (`set`)

Same as [player set effect](#set-effect-set)

#### Scroll (`scroll`)

Write the scroll bonus stats here. It's an object containing scroll names, for each scroll name, write the bonus stat it gives. For example, in the following example, "Scroll for Gloves for ATT 100%" gives attack bonus 1:

```
"Scroll for Gloves for ATT 100%": {
    "attack": 1
}
```

## 中英對照表

TODO

---

如果有東西遺漏或未來被修改的話，你可以增加資訊在 JSON 檔案，並且修改程式碼中的 `ITEM_KEYWORD`, `MAX_EQUIP_SIZE`, `STAT_KEYWORDS`。
