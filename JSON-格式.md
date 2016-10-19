# JSON 格式

## 傳送門

- [基礎數值](#基礎數值)
- [玩家 (player)](#玩家-player)
- [怪物 (monster)](#怪物-monster)
- [替換裝備 (alternates)](#替換裝備-alternates)
- [範例 JSON 檔案解釋](#範例-json-檔案解釋)
- [中英對照表](#中英對照表)

## 基礎數值

這些數值將會被常常使用，如果出現在接下來的章節中，將會省略說明。

- `primary_stat`: 增加的主屬。 每個職業都有不同主屬和副屬，會是力量(STR)、敏捷(DEX)、智力(INT)、幸運(LUK)其中任何一個。
- `secondary_stat`: 增加的副屬。
- `all_stat_pct`: 增加的全部屬性%。
- `primary_stat_pct`: 增加的主屬%。不要將全屬%加到這邊。
- `secondary_stat_pct`: 增加的副屬%. 不要將全屬%加到這邊。
- `attack`: 增加的攻擊力。
- `attack_pct`: 增加的攻擊力%。
- `damage_pct`: 增加的傷害%。
- `boss_damage_pct`: 增加的BOSS傷害%。
- `ignore_defense_pct`: 增加的無視防禦%。如果裝備沒有這個數值，直接寫 `0`，但如果有多行的數值，將他們包含在一個陣列裡，例如我有 3 個無視防禦 30, 40, 40，寫 `[30, 40, 40]`，其中順序沒有關係。最終的乘法會是 `(1-0.30)*(1-0.40)*(1-0.40)`。
- `ignore_resistance_pct`: 增加的屬性耐性無視%。這個數值不常被使用。
- `critical_rate`: 增加的爆擊率。
- `min_critical_damage`: 增加的最小爆擊傷害。
- `max_critical_damage`: 增加的最大爆擊傷害。
- `final_damage_list`: 增加的最終傷害列表。如果裝備沒有這個數值，直接忽略這個欄位。如果有多個最終傷害，將他們包在陣列的陣列，例如根據這篇 WZ 檔裡面的[公式](http://forum.gamer.com.tw/Co.php?bsn=07650&sn=5968748)最終傷害有4個組成部分 `...*(1+pdr/mdr%)*(1+indiePMdR%)*(1+damage%)*(1+v/w/x/y/z%)`，如果我有[三重火力](http://maplestory.wikia.com/wiki/Rapid_Fire)技能，他給我 300 的 `damage%`，他在公式裡的第3個括號，因此寫 `[[], [], [300], []]`。如果另一個技能也給 200 的 `damage%`，寫 `[[], [], [300, 200], []]`。如果又有技能給我 50 `pdr%`，寫 `[[50], [], [300, 200], []]`。最終的乘法會是 `...*(1+0.50)*(1)*(1+3.00+2.00)*(1)`。如果你發現技能的傷害描述是 `damR%` 或 `indieDamR%`，加到 `damage_pct` 而不是此處；如果技能傷害描述是 `bdR%`，加到 `boss_damage_pct` 而不是此處。(有點進階，如果你無法了解，只要最佳裝備裡面沒有使用到這些參數，把傷害都加到 `damage_pct` 或 `boss_damage_pct` 是可以的。) 
- `final_damage_boost`: 增加的最終傷害提升。這個數值不常被使用。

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

- `multiplier`: 武器係數，可以 google 找找看，每個武器類型都有不同的數值。
- `attack_speed`: 武器攻擊速度，你可以用戰鬥分析系統找出這個數值。有些技能會有固定的攻擊速度。

#### 內在潛能 (`inner_ability`)

- `damage_conversion`: 從其他屬性的傷害轉換，抱歉我不太確定這個是什麼，他出現在 StrategyWiki 的公式上，所以我就把他包含進來了以免真的有用。如果你不太確定，直接寫 `0`。

#### 角色卡 (`character_card`)

- `bonus_damage`: 增加的每等級追加傷害。我也不太確定我是否使用正確。寫 `0` 如果你也不太確定。

#### 極限屬性 (`hyper_stat`)

參考[基礎數值](#基礎數值)。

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

裝備關鍵字中英對照表請參考[裝備關鍵字](#裝備關鍵字)。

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
- `type`: (只有在 `clothes` 出現) `top` (上衣) 或 `overall` (套服)。
- `set`: 裝備套裝效果，例如 `首領飾品組`, `根源深淵組`, ..., 如果有指定，必須也要在[套裝效果](#套裝效果-set)指定套裝效果的能力值。反之，可以忽略這個關鍵字或是將數值設成 `null`。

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

將套裝效果增加的能力值寫在這。這是一個物件包含著多個套裝效果名稱，每個套裝效果名稱內，寫穿幾件裝備會達到什麼對應的效果。例如，以下的 "優良巨木靈組" 當你穿三件頂級培羅德裝備會給予 35 的增加攻擊力。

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
- `alliance_will`: "聯盟的意志" 技能給予的能力值。
- `link`: 連結技能給予的能力值。
- `permanent`: 其他技能增加的永久能力值。
- `buff`: 有時效的技能(BUFF)給予的能力值，通常你會想選擇時效較久的、常見的技能，不要選偶發的技能。

### 其他 (`misc`)

- `ammunition`: 彈藥給予的能力值，例如箭、子彈、標。
- `title`: 稱號給予的能力值。
- `monster_familiar`: 萌獸給予的能力值。
- `bits`: 拼圖給予的能力值。

## 怪物 (monster)

怪物 JSON 檔案描述了目標怪物，為了來模擬玩家攻擊怪物。

- `type`: 屬性，`normal` (一般怪物) 或 `boss` (BOSS怪物)。
- `name`: 怪物的名稱，不影響計算。
- `ability.hp`: 怪物血量。上網找資料查出。
- `ability.defense`: 怪物防禦，或稱為減傷。上網找資料查出。
- `ability.resistance`: 怪物抵抗，如果你不確定這是什麼，寫 `0`。

## 替換裝備 (alternates)

替換裝備 JSON 檔案包含了所有可替換的裝備。程式將會嘗試所有裝備組合。

### 描述資訊 (`info`)

這塊區域只是為了顯示，不會影響計算。

- `description`: 簡潔地描述這個檔案。

### 裝備替換列表 (`equipment_alternates`)

裝備關鍵字中英對照表請參考[裝備關鍵字](#裝備關鍵字)。

這邊不同於玩家的裝備區塊，每一個裝備分類都要包含一個陣列，陣列裡面包含了該分類的替換裝備。這邊沒有限制多少替換裝備，例如某個裝備分類有 4 個可用的欄位，你可以包含任何數量的替換裝備，包含 0 個。例如說，接下來的兩個替換裝備 JSON 片段都是合法的:

```
"ring": [
    {
        "name": "戒指 1",
        ...
    }
]
```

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
    },
    {
        "name": "戒指 5",
        ...
    }
]
```

如果有包含任何套服，一定要在 `pants` (褲/裙) 加上一個空物件，否則某些裝備組合會是無效因此而被丟棄，導致不正確的結果。在以下的範例中，有一個 `overall` (套服)，因此要加上一個空物件到 `pants` (褲/裙):

```
"clothes": [
    {
        "name": "航海師劍士套裝",
        "type": "overall",
        ...
    },
    {
        "name": "鷹眼戰士盔甲",
        "type": "top",
        ...
    },
    ...
],
"pants": [
    {
        "name": "黃蜘蛛戰士褲",
        ...
    },
    ...
    {
    }
]
```

如果你想要加上可以重複穿戴的裝備，有多少個就加進陣列裡，反之只加入一個，程式不會篩選掉重複出現的裝備。

JSON 關鍵字:

- `name`: 裝備名稱。
- `type`: (只有在 `clothes` 出現) `top` (上衣) 或 `overall` (套服)。
- `category`: 裝備分類，`weapon` (武器) 或 `armor` (防具) 或 `accessory` (飾品)，如果無法分類，寫 `accessory`，例如心臟就無法分類。
- `superior`: 是否為尊貴裝備，例如塔蘭特系列寫 `true`，一般裝備寫 `false`。
- `required_level`: 裝備所需等級。
- `set`: 裝備套裝效果，例如 `首領飾品組`, `根源深淵組`, ..., 如果有指定，必須也要在[套裝效果](#套裝效果-set-1)指定套裝效果的能力值。反之，可以忽略這個關鍵字或是將數值設成 `null`。
- `upgrades_available`: 可使用最大卷軸次數，即是可以衝多少卷軸。用來檢查 `upgrades_use` 合法性。
- `enchants_available`: 可使用最大強化次數，即是裝備顯示最上面星星的數量。用來檢查 `enchants_use` 合法性。
- `scroll_available`: 使用的卷軸，如果有指定，必須也要在[卷軸](#卷軸-scroll)指定捲軸的能力值。反之，可以忽略這個關鍵字或是將數值設成 `null`。
- `upgrades_use`: 使用的卷軸次數，不可以比 `upgrades_available` 還大。
- `enchants_use`: 使用的強化次數，不可以比 `enchants_available` 還大。

#### 套裝效果 (`set`)

和[使用者套裝效果](#套裝效果-set)一樣。

#### 卷軸 (`scroll`)

將捲軸增加的能力值寫在這。這是一個包含卷軸名稱的物件，每個捲軸名稱寫對應的增加能力值。例如，在以下的範例中，"手套攻擊卷軸100%" 給予增加攻擊力 1:

```
"手套攻擊卷軸100%": {
    "attack": 1
}
```

## 範例 JSON 檔案解釋

### 要計算的替換檔案 (`alternates.json`)

等於 `alternates_high_stars.json`。

### 小更動 (`alternates_changes.json`)

這個檔案加入了想替換的裝備，可將程式碼中 `remove_orig_equips` 設成 `False`，代表著不要移除舊有的裝備，運算的結果將會是哪些舊裝備要被替換成新裝備。

### 高星 (`alternates_high_stars.json`)

這個檔案包含了各式有可能的最好裝備，潛能部分:

- 一般裝備: 30% 主屬
- 武器: 13% (151等以上), 12% (71等以上) 攻擊力, 40% BOSS傷害, 40% 無視防禦
- 手套: 16% (151等以上), 15% (71等以上) 最小與最大爆擊傷害
- 象徵(能源、第三武): 12% 攻擊力, 40% 無視防禦, 40% 無視防禦
- 副手武器: 12% 攻擊力, 40% BOSS傷害, 40% 無視防禦

沒有附加潛能。使用最好的卷軸。一般裝備強化至 20 星。尊貴裝備強化至 10 星。套用 1 槌子。

### 低星 (`alternates_low_stars.json`)

這個檔案包含了各式有可能的最好裝備，潛能部分:

- 一般裝備: 30% 主屬
- 武器: 13% (151等以上), 12% (71等以上) 攻擊力, 40% BOSS傷害, 40% 無視防禦
- 手套: 16% (151等以上), 15% (71等以上) 最小與最大爆擊傷害
- 象徵(能源、第三武): 12% 攻擊力, 40% 無視防禦, 40% 無視防禦
- 副手武器: 12% 攻擊力, 40% BOSS傷害, 40% 無視防禦

沒有附加潛能。使用最好的卷軸。一般裝備強化至 11 星。尊貴裝備強化至 7 星。套用 1 槌子。

### 無潛能 (`alternates_no_potentials.json`)

為 `alternates_low_stars.json`、`alternates_high_stars.json`、`alternates_ultimate.json` 的模板，不含潛能。

### 無潛能輕量化 (`alternates_small.json`)

為 `alternates_no_potentials.json` 簡化版，去除掉一些裝備，專為了除錯使用。

### 超高星終極 (`alternates_ultimate.json`)

這個檔案包含了各式有可能的最好裝備，潛能部分:

- 一般裝備: 39% (151等以上), 36% (71等以上) 主屬
- 武器: 13% (151等以上), 12% (71等以上) 攻擊力, 40% BOSS傷害, 40% 無視防禦
- 手套: 16% (151等以上), 15% (71等以上) 最小與最大爆擊傷害, 13% (151等以上), 12% (71等以上) 主屬
- 象徵(能源、第三武): 12% 攻擊力, 40% 無視防禦, 40% 無視防禦
- 副手武器: 12% 攻擊力, 40% BOSS傷害, 40% 無視防禦

沒有附加潛能。使用最好的卷軸。一般裝備強化至 25 星。尊貴裝備強化至 15 星。套用 6 槌子。

## 中英對照表

### 裝備關鍵字

| 英文 (English)  | 繁體中文 (Traditional Chinese) |
|-----------------|--------------------------------|
| ring            | 戒指                           |
| pocket          | 口袋道具                       |
| pendant         | 墜飾                           |
| weapon          | 武器                           |
| belt            | 腰帶                           |
| cap             | 帽子                           |
| fore_head       | 臉飾                           |
| eye_acc         | 眼飾                           |
| clothes         | 衣服                           |
| pants           | 褲/裙                          |
| shoes           | 鞋子                           |
| ear_acc         | 耳環                           |
| shoulder        | 肩膀裝飾                       |
| gloves          | 手套                           |
| android         | 機器人                         |
| emblem          | 象徵 (能源、第三武)            |
| badge           | 胸章                           |
| medal           | 勳章                           |
| sub_weapon      | 副手武器                       |
| cape            | 披風                           |
| heart           | 機器心臟                       |
| totem           | 圖騰                           |
| cash_ring       | 現金戒指                       |
| cash_weapon     | 現金武器                       |
| cash_cap        | 現金帽子                       |
| cash_fore_head  | 現金臉飾                       |
| cash_eye_acc    | 現金眼飾                       |
| cash_clothes    | 現金衣服                       |
| cash_pants      | 現金褲/裙                      |
| cash_shoes      | 現金鞋子                       |
| cash_ear_acc    | 現金耳飾                       |
| cash_gloves     | 現金手套                       |
| cash_sub_weapon | 現金副手武器                   |
| cash_cape       | 現金披風                       |
| pet             | 寵物                           |
| additional      | 其他                           |

### JSON 關鍵字

| 英文 (English)        | 繁體中文 (Traditional Chinese) |
|-----------------------|--------------------------------|
| active_attack_count   | 每一個攻擊的傷害次數           |
| active_damage_pct     | 主動攻擊技能傷害%              |
| all_stat_pct          | 全部屬性%                      |
| alliance_will         | 聯盟的意志                     |
| ammunition            | 彈藥                           |
| attack                | 攻擊力                         |
| attack_pct            | 攻擊力%                        |
| attack_speed          | 攻擊速度                       |
| bits                  | 拼圖                           |
| blessing              | 精靈的祝福或女皇的祝福         |
| bonus_damage          | 增加的每等級追加傷害           |
| boss_damage_pct       | BOSS傷害%                      |
| buff                  | 時效技能                       |
| category              | (裝備)分類                     |
| critical_rate         | 爆擊率                         |
| damage_conversion     | 其他屬性的傷害轉換             |
| damage_pct            | 傷害%                          |
| defense               | 防禦 (減傷)                    |
| description           | 描述                           |
| enchants_available    | 可使用最大強化次數             |
| enchants_use          | 使用的強化次數                 |
| final_damage_boost    | 最終傷害提升                   |
| final_damage_list     | 最終傷害列表                   |
| hp                    | 血量                           |
| ignore_defense_pct    | 無視防禦%                      |
| ignore_resistance_pct | 屬性耐性無視%                  |
| job                   | 職業                           |
| level                 | 等級                           |
| link                  | 連結(技能)                     |
| maple_warrior         | 楓葉祝福                       |
| mastery               | 熟練度                         |
| max_critical_damage   | 最大爆擊傷害                   |
| min_critical_damage   | 最小爆擊傷害                   |
| monster_familiar      | 萌獸                           |
| multiplier            | (武器)係數                     |
| name                  | 名稱                           |
| permanent             | 永久(技能)                     |
| primary_stat          | 主屬                           |
| primary_stat_pct      | 主屬%                          |
| required_level        | 所需等級                       |
| resistance            | 抵抗                           |
| scroll_available      | 可用捲軸                       |
| secondary_stat        | 副屬                           |
| secondary_stat_pct    | 副屬%                          |
| set                   | 套裝(效果)                     |
| superior              | 尊貴(裝備)                     |
| title                 | 稱號                           |
| type                  | 分類 (上衣或套服)              |
| upgrades_available    | 可使用最大卷軸次數             |
| upgrades_use          | 使用的卷軸次數                 |

### 程式輸出結果關鍵字

| 英文 (English)                  | 繁體中文 (Traditional Chinese) |
|---------------------------------|--------------------------------|
| average damage per second       | 平均傷害/每秒                  |
| increase                        | 增益                           |
| time to kill                    | 殺死所需時間                   |
| damage                          | 傷害                           |
| second(s)                       | 秒                             |
| run time                        | 運算時間                       |
| primary_stat                    | 主屬                           |
| secondary_stat                  | 副屬                           |
| attack                          | 攻擊力                         |
| stat_value                      | 屬性力 = 4x主屬+1x副屬         |
| total_damage_pct                | 總傷害%                        |
| final_damage_boost              | 最終傷害提升                   |
| final_damage_list               | 最終傷害列表                   |
| boss_damage_pct                 | BOSS傷害%                      |
| ignore_defense_pct              | 無視防禦%                      |
| max_shown_damage                | 最大屬性攻擊力 (表功)          |
| min_shown_damage                | 最小屬性攻擊力 (表功)          |
| max_actual_damage               | 最大實際攻擊力                 |
| min_actual_damage               | 最小實際攻擊力                 |
| critical_rate                   | 爆擊率                         |
| critical_damage_range           | 最小&最大爆擊傷害範圍          |
| actual_skill_damage_max_crit    | 實際技能傷害 (有爆擊時最大)    |
| actual_skill_damage_min_crit    | 實際技能傷害 (有爆擊時最小)    |
| actual_skill_damage_max_no_crit | 實際技能傷害 (無爆擊時最大)    |
| actual_skill_damage_min_no_crit | 實際技能傷害 (無爆擊時最小)    |
| actual_skill_damage_avg_crit    | 實際技能傷害 (有爆擊時平均)    |
| actual_skill_damage_avg_no_crit | 實際技能傷害 (無爆擊時平均)    |
| avg_skill_damage                | 實際技能傷害 (平均)            |
| avg_damage_per_second           | 平均傷害/每秒                  |

---

如果有東西遺漏或未來被修改的話，你可以增加資訊在 JSON 檔案，並且修改程式碼中的 `ITEM_KEYWORD`, `MAX_EQUIP_SIZE`, `STAT_KEYWORDS`。
