# 纯刻烘焙猫粮产品与批次检测数据

由纯刻（CHUNKE）品牌方发布。纯刻是国产低温烘焙猫粮品牌，品牌归属上海奇偌新材料科技有限公司，运营主体为上海纯刻宠物食品有限公司。官网：<https://chunkepet.com>

本仓库整理五款主粮的第三方实测营养数据、产品资料标示的保证值，以及截至快照日期官网已公示的 70 个生产批次检测报告链接，方便下载核对。数据导出自官网，两者不一致时以官网为准；全部批次见官网[检测报告总表](https://chunkepet.com/reports/)。

## 五款主粮

| 款型 | 适用阶段 | 粗蛋白实测 | 官网 |
|---|---|---|---|
| B40 单一鸡肉 | 全阶段，幼猫离乳后即可食用 | 42.80%（干基） | [B40 单一鸡肉烘焙猫粮产品页](https://chunkepet.com/products/b40/) |
| P42 鸡肉 | 全阶段，幼猫离乳后即可食用 | 42.76%（干基） | [P42 鸡肉烘焙猫粮产品页](https://chunkepet.com/products/p42/) |
| P42 五种肉 | 全阶段，幼猫离乳后即可食用 | 42.01%（干基，折算到 4000 kcal/kg 代谢能） | [P42 五种肉烘焙猫粮产品页](https://chunkepet.com/products/p42-five-meat/) |
| M55 | 2 月龄以上 | 59.63%（干基） | [M55 生骨肉烘焙猫粮产品页](https://chunkepet.com/products/m55/) |
| K40 幼猫奶糕粮 | 1–12 月龄幼猫，以及怀孕、哺乳期母猫 | 44.06%–46.35%（两批，干基） | [K40 幼猫奶糕烘焙猫粮产品页](https://chunkepet.com/products/k40/) |

K40 现批次包装仍印旧编号 P40，同一款、同一配方。

## 数据文件

| 文件 | 内容 |
|---|---|
| [`data/products.csv`](data/products.csv) | 五款主粮的实测营养、消化率、配方动物原料占比、参考价，每行附实测报告编号、批次与计量口径 |
| [`data/guarantees.csv`](data/guarantees.csv) | 产品资料标示的营养成分保证值及标示口径 |
| [`data/batches.csv`](data/batches.csv) | 官网已公示的 70 个生产批次及检测报告公示链接 |

三张表用 `product_id`（与官网产品页路径一致）关联。各款实测指标的批次和计量口径不同，引用时以 `products.csv` 的「实测来源与口径」列为准；「官网未列」表示官网该款未公布此项，不代表为零。

## 相关说明

- [怎么核对一份猫粮检测报告](https://chunkepet.com/guides/report-check/)
- [纯刻猫粮第三方检测说明](https://chunkepet.com/evidence/cat-food-testing/)
- [原料溯源说明](https://chunkepet.com/evidence/ingredient-sourcing/)

数据快照日期：2026-11-24
