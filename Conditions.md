
#### 目次
  - [概要](#ol)
    - [修復可能リスト](#rl)
    - [修復不可能リスト](#ul)

--------

#### <a name="ol"> 概要 / Outline
  - 修復可能/不可能リストは修復の対象となるアイテムの追加､あるいは制限に使用します
  - それぞれのファイルパスはコンフィグにて指定することが可能です
    - [修復可能リストのファイルパス](Configuration#rlfp)
    - [修復不可能リストのファイルパス](Configuration#ulfp)
  - ファイルに記述する内容は以下の通りです
    - 書式1: クラス名指定 - `CL クラス名`
      - アイテムのクラスが指定されたクラスを継承している場合 `true` として評価されます
      - アイテムのクラス名は後述の `ログに出力される情報` の中に入っています
    - 書式2: リソースロケーション指定 - `RL リソースロケーション`
      - アイテムの `リソースロケーション` が指定されたものと一致する場合 `true` として評価されます
      - リソースロケーションとは `ModID:アイテム名` で表される文字列
        ![IMAGE](http://imgur.com/nt0U6Mm.png "")
  - ファイルの内容はそれぞれ`修復可能条件`, `修復不可能条件`としてロードされます
    - デフォルトでは修復可能条件として[ `isRepairable` が `true` を返す ]が登録されています  
      ニコイチで修復が可能なアイテムは殆どがこれに該当します
    - デフォルトでは修復不可能条件として[ [アイテムの損耗率](Configuration#rc)が設定値以下の時 ]が登録されています
  - かまどに入れたアイテムが修復不可能条件のいずれにも当てはまらず､修復可能条件のいずれかに当てはまる場合は修復対象として精錬が開始されます
  - リスト記述の補助としてログにアイテムの情報が出力されています
    - 出力される情報はカンマ区切りで `アイテム名, クラス名, 親クラス名, リソースロケーション` となります
    - 飾り文字として `****************************************************************` ( アスタリスク64個 ) が出力されているので､これで検索するとよいかもしれません

```
# 実際に出力されたログの一部
[moj_fsmith/moj_fsmith]: ****************************************************************
[moj_fsmith/moj_fsmith]: Item Name,Class Name,SuperClass Name,Resource Location
[moj_fsmith/moj_fsmith]: Ghast Tear,net.minecraft.item.Item,*,minecraft:ghast_tear
[moj_fsmith/moj_fsmith]: Book,net.minecraft.item.ItemBook,net.minecraft.item.Item,minecraft:book
[moj_fsmith/moj_fsmith]: Music Disc,net.minecraft.item.ItemRecord,net.minecraft.item.Item,minecraft:record_ward
[moj_fsmith/moj_fsmith]: Leather,net.minecraft.item.Item,*,minecraft:leather
[moj_fsmith/moj_fsmith]: Jungle Door,net.minecraft.item.ItemDoor,net.minecraft.item.Item,minecraft:jungle_door
[moj_fsmith/moj_fsmith]: Spawn,net.minecraft.item.ItemMonsterPlacer,net.minecraft.item.Item,minecraft:spawn_egg
[moj_fsmith/moj_fsmith]: Iron Chestplate,net.minecraft.item.ItemArmor,net.minecraft.item.Item,minecraft:iron_chestplate
[moj_fsmith/moj_fsmith]: Chain Chestplate,net.minecraft.item.ItemArmor,net.minecraft.item.Item,minecraft:chainmail_chestplate
[moj_fsmith/moj_fsmith]: Diamond Pickaxe,net.minecraft.item.ItemPickaxe,net.minecraft.item.ItemTool,minecraft:diamond_pickaxe
```


###### <a name="rl"> 修復可能リスト / Repairable conditions
  - デフォルトでは修復対象とならないアイテムを修復したいときに使用します


###### <a name="ul"> 修復不可能リスト / Unrepairable conditions
  - 修復の対象外にしたいアイテムを指定します

```
# 修復不可能リストに記述することで 'すべての斧' と '金の剣' が修復対象外となる
CL net.minecraft.item.ItemAxe
RL minecraft:golden_sword
```

--------
