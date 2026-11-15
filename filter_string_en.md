# Write filter string in research

This doc will show how to write "filter string" to choose research projects.

## Select research series

| Expression | Description       | 描述     |
| ---------- | ----------------- | -------- |
| S1         | research series 1 | 一期科研 |
| S2         | research series 2 | 二期科研 |
| S3         | research series 3 | 三期科研 |
| S4         | research series 4 | 四期科研 |
| S5         | research series 5 | 五期科研 |
| S6         | research series 6 | 六期科研 |
| S7         | research series 7 | 七期科研 |
| S8         | research series 8 | 八期科研 |
| S9         | research series 9 | 九期科研 |

## Select project type

| Expression | Description                    | 描述       |
| ---------- | ------------------------------ | ---------- |
| B          | clear main chapter             | 打主线图   |
| C          | free research project          | 白嫖科研   |
| D          | face research                  | 定向科研   |
| E          | disassemble gear               | 装备分解   |
| G          | coins research                 | 金币科研   |
| H          | cube research                  | 魔方科研   |
| Q          | plate research                 | 部件分解   |
| T          | commission research            | 委托科研   |
| DR         | ultra rare face                | 彩科研定向 |
| PRY        | super rare face                | 金科研定向 |
| Neptune    | Neptune                        | 海王星     |
| Monarch    | Monarch                        | 君主       |
| Ibuki      | Ibuki                          | 伊吹       |
| Izumo      | Izumo                          | 出云       |
| Roon       | Roon                           | 罗恩       |
| SaintLouis | Saint Louis                    | 路易九世   |
| Seattle    | Seattle                        | 西雅图     |
| Georgia    | Georgia                        | 佐治亚     |
| Kitakaze   | Kitakaze                       | 北风       |
| Azuma      | Azuma                          | 吾妻       |
| Friedrich  | Friedrich der Große            | 腓特烈大帝 |
| Gascogne   | Gascogne                       | 加斯科涅   |
| Champagne  | Champagne                      | 香槟       |
| Cheshire   | Cheshire                       | 柴郡       |
| Drake      | Drake                          | 德雷克     |
| Mainz      | Mainz                          | 美因茨     |
| Odin       | Odin                           | 奥丁       |
| Anchorage  | Anchorage                      | 安克雷奇   |
| Hakuryu    | Hakuryū                        | 白龙       |
| Agir       | Ägir                           | 埃吉尔     |
| August     | August von Parseval            | 奥古斯特·冯·帕塞瓦尔 |
| Marcopolo  | Marco Polo                     | 马可·波罗  |
| Plymouth | Plymouth | 普利茅斯 |
| Rupprecht | Prinz Rupprecht | 鲁普雷希特亲王 |
| Harbin | Harbin | 滨江 |
| Chkalov | Chkalov | 契卡洛夫 |
| Brest | Brest | 布雷斯特 |
| Kearsarge | Kearsarge | 奇尔沙治 |
| Shimanto | Shimanto | 四万十 |
| Schultz | Felix Schultz | 菲利克斯·舒尔茨 |
| Hindenburg | Hindenburg | 兴登堡 |
| Flandre | Flandre | 弗兰德尔 |
| Napoli | Napoli | 那不勒斯 |
| Nakhimov | Admiral Nakhimov | 纳希莫夫海军上将 |
| Halford | Halford | 哈尔福德 |
| Bayard | Bayard | 贝亚德 |
| Daisen | Daisen | 大山 |
| GoudenLeeuw | Gouden Leeuw | 金狮 |
| Mecklenburg | Mecklenburg | 梅克伦堡 |
| Dmitri | Dmitri Donskoi | 迪米特里·顿斯科伊 |
| Kansas | Kansas | 堪萨斯 |
| Vittorio | Vittorio Cuniberti | 维托里奥·库尼贝尔蒂 |
| Valparaiso | Valparaíso | 瓦尔帕莱索 |
| MaxImmelmann | Max Immelmann | 马克斯·殷麦曼 |
| Duncan | Duncan | 邓肯 |
| Takahashi | Takahashi | 高梁 |
| Orage | Orage | 暴风雨 |

## Select research duration

Use the duration in hours, such as `0.5`, `6`, `12`.

## Create filter string

Link the selection with dash `-` , such as `S3-DR-0.5`, `S3-Q-0.5`,  `Q-1`.

- Selections are all optional.
- You link without dash, such as `S3DR0.5` and `Q1`.
- You can use lowercase. It's not case sensitive.

Connect projects with greater than symbol `>` , such as

```
S3-DR-0.5 > Q-0.5 > S3-H-1 > S3-DR-2.5 > Q-1 > shortest
```

Alas will select research project from the left to the right. If no research matched, alas will do nothing. B (clear main chapter) and E (disassemble gear) will not be selected.

Some build-in strings:

- `shortest`, get the research project with the shortest duration. Equal to:

```
0.5 > 1 > 1.5 > 2 > 2.5 > 3 > 4 > 5 > 6 > 8 > 10 > 12
```

- `cheapest`, get the research project with the lowest cost. Equal to:

```
Q1 > Q2 > T3 > T4 > Q4 > C6 > T6 > C8 > C12 > G1.5 > D2.5 > G2.5 > D5 > Q0.5 > G4 > D8 > H1 > H2 > H0.5 > D0.5 > H4
```

- `reset`, example `x-xx > reset > x-xx`. Alas will refresh projects when selection reach there. If reset is already used today, do nothing.



## Use your filter string in Alas

Open config/alas.ini , search `research_filter_string`, and paste filter string there, like this:

Choose "research_filter_prefix" to be "customized" in Alas GUI, and press "run" to save settings.

```
research_filter_string = S3-DR-0.5 > S3-0.5 > Q0.5 > cheapest
```



## Some pre-written filter string

- `series_4` Do series 4, need gears, use cubes and coins.

```
S4-DR0.5 > S4-0.5 > Q0.5 > S4-DR8 > S4-DR5 > S4-DR2.5 > S4-H4 > S4-H2 > S4-H1 > S4-Q1 > S4-Q2 > S4-PRY8 > S4-PRY5 > S4-PRY2.5 > S4-G1.5 > S4-G2.5 > reset > shortest
```

- `series_3_fastest` Do series 3 ASAP, whatever it costs. 

```
S3-DR-0.5 > S3-0.5 > S3-DR-2.5 > S3-H-1 > S3-H-4 > S3-H-2 > S3-DR-8 > S3-DR-5 > Q1 > Q2 > reset > shortest
```

- `series_3` Do series 3, need gears, use cubes and coins.

```
S3-DR-0.5 > S3-0.5 > Q0.5 > S3-DR-2.5 > S3-DR-8 > S3-DR-5 > S3-H-1 > S3-H-4 > S3-H-2 > Q1 > Q2 > Q4 > reset > G1.5 > G2.5 > cheapest
```

- `series_3_than_2` Do series 3, also consider series 2, need gears, use cubes and coins. 

```
S3-DR-0.5 > S3-0.5 > S2-DR-0.5 > Q0.5 > S3-DR-2.5 > S3-DR-8 > S3-DR-5 > S3-H-1 > S3-H-4 > S3-H-2 > S2-DR-2.5 > S2-DR-8 > S2-DR-5 > Q1 > Q2 > Q4 > reset > G1.5 > G2.5 > cheapest
```

- `free_research_only` Do free research only.

```
C12 > C8 > C6 > Q1 > Q2 > Q4 > T3 > T4 > T6 > reset > cheapest
```

- `cubes_to_chips` Consume cubes in exchange of chips, need gears.

```
Q0.5 > H0.5 > H1 > H2 > H4 > Q1 > Q2 > Q4 > reset > G1.5 > G2.5 > cheapest
```

