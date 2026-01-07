# Write filter string in reward shop

本文档将阐述如何编写"过滤字符串"来选择商店物品.

tip:商店过滤器留空会执行默认配置，而仅输入一个空格将不进行购买操作。

## Select items 选择商品

### General shop 军火商

| Expression | Description     | 描述         |
| ---------- | --------------- | ------------ |
| Box        | Equipment Boxes | 科技箱       |
| Book       | Skill Books     | 舰艇教材     |
| Food       | Foods           | 后宅食物     |
| Plate      | Plates          | 强化部件     |
| Cube       | Cube            | 魔方         |
| Drill      | Drill           | 快速完成工具 |

### Guild shop 舰队商店

| Expression | Description             | 描述       |
| ---------- | ----------------------- | ---------- |
| Box        | Equipment Boxes         | 科技箱     |
| Book       | Skill Books             | 舰艇教材   |
| Food       | Foods                   | 后宅食物   |
| Plate      | Plates                  | 强化部件   |
| Retrofit   | Retrofit Blueprints     | 改造图纸   |
| PR         | PRY Research Blueprints | 金定向蓝图 |
| Cat        | Cat Boxes               | 喵箱       |
| Chip       | Cognitive Chips         | 心智单元   |

### Medal shop 兑换商店

| Expression      | Description             | 描述       |
| --------------- | ----------------------- | ---------- |
| Book            | Skill Books             | 舰艇教材   |
| Food            | Foods                   | 后宅食物   |
| Plate           | Plates                  | 强化部件   |
| Retrofit        | Retrofit Blueprints     | 改造图纸   |
| PR              | PRY Research Blueprints | 金定向蓝图 |
| DR              | DR Research Blueprints  | 彩定向蓝图 |
| Bulin           | Bulin                   | 布里       |
| SpecializedCore | Specialized Core        | 特装原型   |  

### Merit shop 军需商店

| Expression | Description     | 描述   |
| ---------- | --------------- | ------ |
| Box        | Equipment Boxes | 科技箱 |
| Bulin      | Bulin           | 布里   |
| Cube       | Cube            | 魔方   |

### Core shop 核心商店

| Expression | Description       | 描述       |
| ---------- | ----------------- | ---------- |
| Chip       | Cognitive Chips   | 心智单元   |
| Array      | Cognitive Chips Ⅱ | 心智单元 Ⅱ |

### Voucher shop 大世界特别兑换商店（每月白票商店）

| Expression   | Description       | 描述         |
| ------------ | ----------------- | ------------ |
| Book         | Skill Books       | 舰艇教材     |
| Coin         | Coin / Gold       | 物资         |
| HECombatPlan | 2x Book / Plan    | 高效作战指令 |
| Logger       | OS Loggers        | 坐标记录仪   |
| Tuning       | OS Tuning sample  | 效能样本     |
| Fragment     | Crystal Fragments | 破碎的结晶   |

### OS shop 大世界港口商店

| Expression                     | Description                       | 描述              |
| ------------------------------ | --------------------------------- | ----------------- |
| ActionPoint                    | Action Point                      | 能源补给箱        |
| CrystallizedHeatResistantSteel | Crystallized Heat Resistant Steel | 结晶化热强钢      |
| DevelopmentMaterial            | Development Material              | 装备研发物资箱    |
| EnergyStorageDevice            | Energy Storage Device             | 塞壬能源储存容器  |
| GearDesignPlan                 | Gear Design Plan                  | 装备研发图纸      |
| GearPart                       | Gear Part                         | 装备突破部件      |
| Logger                         | OS Loggers                        | 坐标记录仪        |
| METARedBook                    | META General Tactics Books        | META 通用战术教材 |
| NanoceramicAlloy               | Nanoceramic Alloy                 | 纳米陶铝合金      |
| NeuroplasticProstheticArm      | Neuroplastic Prosthetic Arm       | 可塑性机械臂      |
| OrdnanceTestingReport          | Ordnance Testing Report           | 实验计划          |
| PlateRandom                    | PlateRandom                       | 未知装备部件      |
| PurpleCoins                    | Purple Coins                      | 特别兑换凭证      |
| RepairPack                     | RepairPack                        | 维修箱            |
| SupercavitationGenerator       | Supercavitation Generator         | 超空泡发生器      |
| Tuning                         | OS Tuning sample                  | 效能样本          |

## Select type/tier

### Types 种类

**`Box`, `Book`, `Plate`, `Retrofit` can't specify its type in guild shop filter string. Select types in corresponding selectors, and use string without type.**  
**不支持在舰队商店过滤字符串中指定科技箱、教材、强化部件、改造图纸的种类。使用不带种类的字符串，然后在其对应的下拉框中选择种类。**

| Box type | Description                | 描述             |
| -------- | -------------------------- | ---------------- |
| `Box`    | Any types of equipment box | 任意类型的科技箱 |

| Book type    | Description       | 描述           |
| ------------ | ----------------- | -------------- |
| `Book`       | Any types of book | 任意类型的教材 |
| `BookRed`    | Red book          | 红书           |
| `BookBlue`   | Blue book         | 蓝书           |
| `BookYellow` | Yellow book       | 黄书           |

| Plate type     | Description        | 描述               |
| -------------- | ------------------ | ------------------ |
| `Plate`        | Any types of plate | 任意类型的强化部件 |
| `PlateGeneral` | General plate      | 通用部件           |
| `PlateGun`     | Gun plate          | 主炮部件           |
| `PlateTorpedo` | Torpedo plate      | 鱼雷部件           |
| `PlateAntiair` | Antiair plate      | 防空炮部件         |
| `PlatePlane`   | Plane plate        | 舰载机部件         |
| `PlateRandom`  | Random plate       | 未知装备部件       |

| Retrofit type | Description               | 描述      |
| ------------- | ------------------------- | ------- |
| `Retrofit`    | Any types of retrofit     | 任意类型的图纸 |
| `RetrofitDD`  | Destroyer retrofit        | 驱逐改造图纸  |
| `RetrofitCL`  | Cruiser retrofit          | 巡洋改造图纸  |
| `RetrofitBB`  | Battle ship retrofit      | 战列改造图纸  |
| `RetrofitCV`  | Aircraft carrier retrofit | 航母改造图纸  |

| Logger type     | Description         | 描述         |
| --------------- | ------------------- | ---------- |
| `Logger`        | Any types of logger | 任意类型的坐标记录仪 |
| `LoggerAbyssal` | Abyssal zone logger | 塞壬坐标记录仪    |
| `LoggerObscure` | Obscure zone logger | 海域坐标记录仪    |

| Tuning type            | Description                | 描述               |
| ---------------------- | -------------------------- | ---------------- |
| `Tuning`               | Any types of Tuning sample | 任意类型的效能样本或强力效能样本 |
| `TuningCombat`         | Tuning combat T2           | 强力效能样本-攻击        |
| `TuningOffense`        | Tuning offense T2          | 强力效能样本-耐久        |
| `TuningSurvival`       | Tuning survival T2         | 强力效能样本-恢复        |
| `TuningSample`         | Any types of Tuning Sample | 任意类型的效能样本        |
| `TuningSampleCombat`   | Tuning combat T1           | 效能样本-攻击          |
| `TuningSampleOffense`  | Tuning offense T1          | 效能样本-耐久          |
| `TuningSampleSurvival` | Tuning survival T1         | 效能样本-恢复          |

| Tuning type            | Description                | 描述                   |
| ---------------------- | -------------------------- | ---------------------- |
| `GearPart`             | Any types of Gear part     | 任意类型的突破部件      |
| `GearPartPrototype`    | Gear part prototype        | 试作型突破部件         |
| `GearPartSpecialized`  | Gear part specialized      | 特装型突破部件         |

### Tiers

Add `T[Tier]` after items can specify its tier.  
在商品后添加 `T[Tier]` 可以指定稀有度。

| Item                  | Available tires 可用的稀有度                             | Examples 示例                                          |
| --------------------- | -------------------------------------------------- | ---------------------------------------------------- |
| ActionPoint           | `20, 50, 100`                                      | `ActionPoint20`, `ActionPoint100`                    |
| Book                  | `1-3`(General), `2-3`(Guild, Medal), `4` (Voucher) | `BookT3`, `BookRedT3`                                |
| Box                   | `1-4`(General, Merit), `3-4`(Guild), `1`(Medal)    | `BoxT1`, `BoxT4`                                     |
| Bulin                 | `1-2`(Medal, Merit)                                | `BulinT1`, `BulinT2`                                 |
| DevelopmentMaterial   | `1-3`                                              | `DevelopmentMaterialT1`, `DevelopmentMaterialT3`     |
| Food                  | `1, 2, 4-6`(General), `4-6`(Guild)                 | `FoodT1`, `FoodT6`                                   |
| GearDesignPlan        | `2, 3`                                             | `GearDesignPlanT2`, `GearDesignPlanT3`               |
| Logger                | `5-6`(Voucher)                                     | `LoggerT5`, `LoggerT6`                               |
| LoggerAbyssal         | `4-6`                                              | `LoggerAbyssalT4`, `LoggerAbyssalT6`                 |
| LoggerObscure         | `2-6`                                              | `LoggerObscureT2`, `LoggerObscureT6`                 |
| METARedBook           | `1, 2`(Voucher)                                    | `METARedBookT1`, `METARedBookT2`                     |
| OrdnanceTestingReport | `1-3`                                              | `OrdnanceTestingReportT1`, `OrdnanceTestingReportT3` |
| Plate                 | `1-3`(General), `2-4`(Guild)                       | `PlateT4`, `PlateGeneralT3`                          |
| PlateRandom           | `4`                                                | `PlateRandomT4`                                      |
| Retrofit              | `1-3`(Medal), `2-3`(Guild)                         | `RetrofitT3`, `RetrofitDDT3`                         |
| Retrofit              | `1-3`(Medal), `2-3`(Guild)                         | `RetrofitT3`, `RetrofitDDT3`                         |


**`BoxT1` in Medal shop is `Submarine Tech Box`.**  
**兑换商店中的 `深海潜航新手装备箱` 是 `BoxT1`。**

### Research Blueprints 科研蓝图

**Guild shop only support `PRS1`, `PRS2`, `PRS3` and `PR`, Select ship in corresponding selectors**  
**舰队商店中只支持 `PRS1`, `PRS2`, `PRS3` 和 `PR`，然后在对应的下拉框中选择舰船**

| Expression       | Description            | 描述           |
| ---------------- | ---------------------- | -------------- |
| `PR`             | PR blueprint           | 金定向蓝图     |
| `DR`             | DR blueprint           | 彩定向蓝图     |
| `PRS1`           | series 1 PRY blueprint | 一期金定向蓝图 |
| `PRS2`           | series 2 PRY blueprint | 二期金定向蓝图 |
| `PRS3`           | series 3 PRY blueprint | 三期金定向蓝图 |
| `DRS1`           | series 1 DR blueprint  | 一期彩定向蓝图 |
| `DRS2`           | series 2 DR blueprint  | 二期彩定向蓝图 |
| `DRS3`           | series 3 DR blueprint  | 三期彩定向蓝图 |
| `PRNeptuneS1`    | Neptune                | 海王星         |
| `PRMonarchS1`    | Monarch                | 君主           |
| `PRIbukiS1`      | Ibuki                  | 伊吹           |
| `PRIzumoS1`      | Izumo                  | 出云           |
| `PRRoonS1`       | Roon                   | 罗恩           |
| `PRSaintLouisS1` | Saint Louis            | 路易九世       |
| `PRSeattleS2`    | Seattle                | 西雅图         |
| `PRGeorgiaS2`    | Georgia                | 佐治亚         |
| `PRKitakazeS2`   | Kitakaze               | 北风           |
| `DRAzumaS2`      | Azuma                  | 吾妻           |
| `DRFriedrichS2`  | Friedrich der Große    | 腓特烈大帝     |
| `PRGascogneS2`   | Gascogne               | 加斯科涅       |
| `PRChampagneS3`  | Champagne              | 香槟           |
| `PRCheshireS3`   | Cheshire               | 柴郡           |
| `DRDrakeS3`      | Drake                  | 德雷克         |
| `PRMainzS3`      | Mainz                  | 美因茨         |
| `PROdinS3`       | Odin                   | 奥丁           |

Can omit the `S#` notation for named blueprints `PRNeptuneS1 == PRNeptune`

## Create filter string 创建过滤字符串

Connect items with greater than symbol `>` , such as
用大于号 `>` 连接商品, 比如

```
Cube > PlateGeneralT3 > PlateT3 > FoodT6 > Food > BoxT3
```

Alas 会从左到右地选择商品进行购买。如果没有商品符合要求，什么都不做。
Alas will select items from the left to the right. If no items matched, alas will do nothing.

## Some example filter string 过滤字符串示例

### General shop 军火商

```
Cube > BookRedT3 > BookYellowT3 > FoodT6 > FoodT5 > PlateGeneralT3
```

### Guild shop 舰队商店

```
PlateT4 > BookT3 > PRBP > CatT3 > Chip > Retrofit > FoodT6 > FoodT5 > CatT2 > BoxT4
```

### Medal shop 兑换商店

```
DRBP > PRBP > BookRed > BookYellow > Bulin > RetrofitT3 > PlateGeneralT3 > Food
```

### Merit shop 军需商店

```
Cube > Bulin > BoxT3
```

### Core shop 核心商店

```
Chip > Array
```

### Voucher shop 大世界特别兑换商店（每月白票商店）

```
LoggerAbyssal > LoggerObscure > HECombatPlan > Tuning > Book > Coin
```
### OS shop 大世界港口商店过滤器

The following is a recommended custom configuration, with the sorting order based on the Azur Lane WIKI Operation Siren Exchange Ranking version 20260104.
以下是一个推荐的自定义配置，排序顺序根据碧蓝航线WIKi大世界兑换榜20260104版本。

```
CostYellowCoins:
> ActionPoint > PurpleCoins
> LoggerObscureT6 > LoggerAbyssalT6 > LoggerObscureT5 > LoggerAbyssalT4 > LoggerAbyssalT4 > EnergyStorageDevice
> CostPurpleCoins:
> GearDesignPlanT3 > PlateRandomT4 > DevelopmentMaterialT3 > GearPartPrototype > GearPartSpecialized
> GearDesignPlanT2 > OrdnanceTestingReportT3 > OrdnanceTestingReportT2
> CrystallizedHeatResistantSteel> NanoceramicAlloy > NeuroplasticProstheticArm > SupercavitationGenerator > METARedBook
> OrdnanceTestingReportT1 > DevelopmentMaterial > Tuning
```