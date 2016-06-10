
##### このModのコンフィグで設定可能な項目は以下の通りです
  - [ログ出力許可](#alo)
  - [修理条件](#rc)
  - [エンチャントの保持](#ke)


--------

#### <a name="alo"> ログ出力許可 / Allow log output
  - アイテムの情報をログファイルに出力する機能の有効/無効を指定する
  - コンフィグファイル上の名前は `allow_log_output`
  - `false` / `true` のどちらかを指定可能で､それぞれ `無効` / `有効` を意味する｡ [ 初期値は `false` ]
  - 出力される情報はカンマ区切りで `アイテム名称, クラス名, 親クラス名, リソースロケーション` となる
  - ヘッダとして `Item Name,Class Name,SuperClass Name,Resource Location` という文字列が出力されるので、これを目安にログを検索するとよいかもしれません

```
# 実際に出力されたログの一部
[moj_fsmith/moj_fsmith]: ****************************************************************
[moj_fsmith/moj_fsmith]: Item Name,Class Name,SuperClass Name,Resource Location
[moj_fsmith/moj_fsmith]: Clock,net.minecraft.item.ItemClock,net.minecraft.item.Item,minecraft:clock
[moj_fsmith/moj_fsmith]: Leather Boots,net.minecraft.item.ItemArmor,net.minecraft.item.Item,minecraft:leather_boots
[moj_fsmith/moj_fsmith]: Iron Horse Armor,net.minecraft.item.Item,net.minecraftforge.fml.common.registry.IForgeRegistryEntry$Impl,minecraft:iron_horse_armor
[moj_fsmith/moj_fsmith]: Pumpkin Seeds,net.minecraft.item.ItemSeeds,net.minecraft.item.Item,minecraft:pumpkin_seeds
[moj_fsmith/moj_fsmith]: Shears,net.minecraft.item.ItemShears,net.minecraft.item.Item,minecraft:shears
[moj_fsmith/moj_fsmith]: Birch Door,net.minecraft.item.ItemDoor,net.minecraft.item.Item,minecraft:birch_door
[moj_fsmith/moj_fsmith]: Nether Brick,net.minecraft.item.Item,net.minecraftforge.fml.common.registry.IForgeRegistryEntry$Impl,minecraft:netherbrick
[moj_fsmith/moj_fsmith]: Nether Quartz,net.minecraft.item.Item,net.minecraftforge.fml.common.registry.IForgeRegistryEntry$Impl,minecraft:quartz
```
--------

#### <a name="rc"> 修理条件 / Repair condition
  - アイテムの修理が可能となる損耗率をパーセンテージで指定する
    - 損耗率の算出方法は次の通り `100 / ( 最大耐久値 / 使用回数 )`  
      ダイヤツールで使用回数が `700` の場合 `100 / ( 1561 / 700 )` = `44.84` となる
  - コンフィグファイル上の名前は `repair_condition`
  - 浮動小数点数の指定が可能｡ [ 初期値は `50.0` ]
  - [ _アイテムの損耗率がこの値を超えているとき_ ]に修理が可能となる
    - つまり､ `0` を指定すれば新品のアイテムでも修理が可能となる

--------

#### <a name="ke"> エンチャントの保持 / Keep enchantment
  - アイテムのエンチャントを保持したまま修理する機能の有効/無効を指定する
  - コンフィグファイル上の名前は `keep_enchantment`
  - `false` / `true` のどちらかを指定可能で､それぞれ `無効` / `有効` を意味する｡ [ 初期値は `true` ]

--------
