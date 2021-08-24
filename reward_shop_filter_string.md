# Write filter string in reward shop

本文档将阐述如何编写"过滤字符串"来选择商店物品.

## Select items 选择商品

### General shop 军火商

| Expression | Description         | 描述     |
| ---------- | ------------------- | ------- |
| Box        | Equipment Boxes     | 装备箱   |
| Book       | Skill Books         | 舰艇教材 |
| Food       | Foods               | 后宅食物 |
| Plate      | Plates              | 强化部件 |
| Cubic      | Cubic               | 魔方     |
| Drill      | Drill               | 快速完成工具 |

### Guild shop 舰队商店

| Expression | Description         | 描述     |
| ---------- | ------------------- | ------- |
| Box        | Equipment Boxes     | 装备箱   |
| Book       | Skill Books         | 舰艇教材 |
| Food       | Foods               | 后宅食物 |
| Plate      | Plates              | 强化部件 |
| Retrofit   | Retrofit Blueprints | 改造图纸 |
| PRBP       | PRY Research Blueprints | 金科研图纸 |
| Cat        | Cat Boxes           | 喵箱     |
| Chips      | Cognitive Chips     | 心智单元 | 

### Medal shop 兑换商店

| Expression | Description         | 描述     |
| ---------- | ------------------- | ------- |
| Book       | Skill Books         | 舰艇教材 |
| Food       | Foods               | 后宅食物 |
| Plate      | Plates              | 强化部件 |
| Retrofit   | Retrofit Blueprints | 改造图纸 |
| PRBP       | PRY Research Blueprints | 金科研图纸 |
| DRBP       | DR Research Blueprints | 彩科研图纸 |
| Bulin      | Bulin               | 布里     |

### Merit shop 军需商店

| Expression | Description         | 描述     |
| ---------- | ------------------- | ------- |
| Box        | Equipment Boxes     | 装备箱   |
| Bulin      | Bulin               | 布里     |
| Cubic      | Cubic               | 魔方     |


## Select type/tire

### Types 种类

**`Box`, `Book`, `Plate`, `Retrofit` can't specify its type in guild shop filter string. Select types in corresponding selectors, and use string without type.**  
**不支持在舰队商店过滤字符串中指定科技箱、教材、强化部件、改造图纸的种类。使用不带种类的字符串，然后在其对应的下拉框中选择种类。**


| Box type     | Description                | 描述            |
| ------------ | -------------------------- | --------------- |
| `Box`        | Any types of equipment box | 任意类型的科技箱  |

| Book type    | Description               | 描述            |
| ------------ | ------------------------- | -------------- |
| `Book`       | Any types of book         | 任意类型的教材   |
| `BookRed`    | Red book                  | 红书            |
| `BookBlue`   | Blue book                 | 蓝书            |
| `BookYellow` | Yellow book               | 黄书            |

| Plate type     | Description               | 描述              |
| -------------- | ------------------------- | ---------------- |
| `Plate`        | Any types of plate        | 任意类型的强化部件 |
| `PlateGeneral` | General plate             | 通用部件          |
| `PlateGun`     | Gun plate                 | 主炮部件          |
| `PlateTorpedo` | Torpedo plate             | 鱼雷部件          |
| `PlateAntiair` | Antiair plate             | 防空炮部件        |
| `PlatePlane`   | Plane plate               | 舰载机部件        |

| Retrofit type | Description               | 描述            |
| ------------- | ------------------------- | --------------- |
| `Retrofit`    | Any types of retrofit     | 任意类型的教材   |
| `RetrofitDD`  | Destroyer retrofit        | 驱逐改造图纸     |
| `RetrofitCL`  | Cruiser retrofit          | 巡洋改造图纸     |
| `RetrofitBB`  | Battle ship retrofit      | 战列改造图纸     |
| `RetrofitCV`  | Aircraft carrier retrofit | 航母改造图纸     |

### Tires

Add `T[Tire]` after items can specify its tire.  
在商品后添加 `T[Tire]` 可以指定稀有度。

| Item       | Available tires 可用的稀有度         | Examples 示例                   |
| ---------- | ----------------------------------- | ------------------------------  |
| Box        | `1-4`(General, Merit), `3-4`(Guild), `1`(Medal) | `BoxT1`, `BoxT4`    |
| Book       | `1-3`(General), `2-3`(Guild, Medal) | `BookT3`, `BookRedT3`           |
| Food       | `1, 2, 4-6`(General), `4-6`(Guild)  | `FoodT1`, `FoodT6`              |
| Plate      | `1-3`(General), `2-4`(Guild)        | `PlateT4`, `PlateGeneralT3`     |
| Retrofit   | `1-3`(Medal), `2-3`(Guild)          | `RetrofitT3`, `RetrofitDDT3`    |
| Bulin      | `1-2`(Medal, Merit)                 | `BulinT1`, `BulinT2`            |

**`BoxT1` in Medal shop is `Submarine Tech Box`.**  
**兑换商店中的 `深海潜航新手装备箱` 是 `BoxT1`。**

### Research Blueprints 科研蓝图

**Guild shop only support `PR1DP`, `PR2DP`, `PR3DP` and `PRDP`, Select ship in corresponding selectors**  
**舰队商店中只支持 `PR1DP`, `PR2DP`, `PR3DP` 和 `PRDP`，然后在对应的下拉框中选择舰船**

| Expression       | Description               | 描述       |
| ---------------- | ------------------------- | ---------- |
| `PRBP`           | PR blueprint              | 金定向蓝图 |
| `DRBP`           | DR blueprint              | 彩定向蓝图 |
| `PR1BP`          | series 1 PRY blueprint    | 一期金定向蓝图 |
| `PR2BP`          | series 2 PRY blueprint    | 二期金定向蓝图 |
| `PR3BP`          | series 3 PRY blueprint    | 三期金定向蓝图 |
| `DR1BP`          | series 1 DR blueprint     | 一期彩定向蓝图 |
| `DR2BP`          | series 2 DR blueprint     | 二期彩定向蓝图 |
| `DR3BP`          | series 3 DR blueprint     | 三期彩定向蓝图 |
| `PRNeptuneBP`    | Neptune                   | 海王星     |
| `PRMonarchBP`    | Monarch                   | 君主       |
| `PRIbukiBP`      | Ibuki                     | 伊吹       |
| `PRIzumoBP`      | Izumo                     | 出云       |
| `PRRoonBP`       | Roon                      | 罗恩       |
| `PRSaintLouisBP` | Saint Louis               | 路易九世   |
| `PRSeattleBP`    | Seattle                   | 西雅图     |
| `PRGeorgiaBP`    | Georgia                   | 佐治亚     |
| `PRKitakazeBP`   | Kitakaze                  | 北风       |
| `DRAzumaBP`      | Azuma                     | 吾妻       |
| `DRFriedrichBP`  | Friedrich der Große       | 腓特烈大帝 |
| `PRGascogneBP`   | Gascogne                  | 加斯科涅   |
| `PRChampagneBP`  | Champagne                 | 香槟       |
| `PRCheshireBP`   | Cheshire                  | 柴郡       |
| `DRDrakeBP`      | Drake                     | 德雷克     |
| `PRMainzBP`      | Mainz                     | 美因茨     |
| `PROdinBP`       | Odin                      | 奥丁       |


## Create filter string 创建过滤字符串

Connect items with greater than symbol `>` , such as
用大于号 `>` 连接商品, 比如

```
Cubic > PlateGeneralT3 > PlateT3 > FoodT6 > Food > BoxT3
```

Alas 会从左到右地选择商品进行购买。如果没有商品符合要求，什么都不做。
Alas will select items from the left to the right. If no items matched, alas will do nothing.

## Some example filter string 过滤字符串示例

### General shop 军火商

```
Cubic > BookRedT3 > BookYellowT3 > FoodT6 > FoodT5 > PlateGeneralT3
```

### Guild shop 舰队商店

```
PlateT4 > BookT3 > PRBP > CatT3 > Chips > Retrofit > FoodT6 > FoodT5 > CatT2 > BoxT4
```

### Medal shop 兑换商店

```
DRBP > PRBP > BookRed > BookYellow > Bulin > RetrofitT3 > PlateGeneralT3 > Food 
```

### Merit shop 军需商店

```
Cubic > Bulin > BoxT3
```