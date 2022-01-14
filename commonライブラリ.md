# commonライブラリ

common名前空間に実装されているライブラリをまとめる。

## 目次
* [プレイヤー名取得](#get/player/name/)  
* [プレイヤーインベントリ取得](#get/player/nbt/inventory)

<a id="get/player/name/"><a/>
# プレイヤー名取得
指定したプレイヤーのMCIDを取得してストレージに保存する。  
* 入力

| 種類 | データ | 説明 |
| - | - | -  |
| execute | as player | MCIDを取得するプレイヤー(複数指定可) |

* 出力  

| 種類 | データ | 説明 |
| - | - | -  |
| storage | common: PlayerNames[] | プレイヤー名 ​|
| score | @s PlayerNameNumber | 記録された順番 |

前回までのデータを残さないために、ライブラリ実行前もしくはすべての処理終了後に必ず`function common:get/player/name/reset`を実行すること。

<a id="get/player/nbt/inventory"></a>
# プレイヤーインベントリ取得
指定したプレイヤーのInventoryを取得、整理する。    
* 入力

| 種類 | データ | 説明 |
| - | - | -  |
| execute | as player | nbtを取得するプレイヤー(1人) |

* 出力

| 種類 | データ | 説明 |
| - | - | -  |
| storage | common: Inventorys | 整理されたインベントリ群 |
| storage | Inventorys.Inventory[] | プレイヤーのインベントリ |
| storage | Inventorys.ArmorItems[] | 防具のみに整理 |
| storage | Inventorys.HandItems[] | 手持ちのみに整理 |
| storage | Inventorys.SelectedItem | 利き手に持っているアイテム |
