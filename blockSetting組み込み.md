## 組み込む機能

1. モデル(各プラグインのブロックSettingモデルで下記を記述する)
  * $useTable = false;
  * BlockBaseModelを継承
  * $actAs指定(Blocks.BlockSetting)

## 参考プラグイン

* 通常：Blogs https://github.com/NetCommons3/Blogs
* アンケートベース：アンケート https://github.com/NetCommons3/Questionnaires

## 組み込み詳細

### App::uses()設定

以下の２つを設定します

* BlockBaseModel - useTable=falseでも beforeSave(),afterSave()するクラス
* BlockSettingBehavior - BlockSettingの取得や保存をする

https://github.com/NetCommons3/Blogs/blob/8fe786edae05c6466ee8ca4a2cb49601ca4454bc/Model/BlogSetting.php#L14-L15

### BlockBaseModel 組み込み

組込み後、各プラグイン側のBlockSettingテーブルは不要になるため、$useTable = false にします。
https://github.com/NetCommons3/Blogs/blob/8fe786edae05c6466ee8ca4a2cb49601ca4454bc/Model/BlogSetting.php#L30

useTable = falseでsaveすると必ずfalseになるので、throwしないように修正します。
https://github.com/NetCommons3/Blogs/blob/8fe786edae05c6466ee8ca4a2cb49601ca4454bc/Model/BlogSetting.php#L85-L86

### BlockSettingBehavior組み込み

BehaviorのSettingは各プラグインで必要なものを設定します。
https://github.com/NetCommons3/Blogs/blob/8fe786edae05c6466ee8ca4a2cb49601ca4454bc/Model/BlogSetting.php#L46-L53

共通的なSettingは BlockSettingBehavior のConstにあります。
https://github.com/NetCommons3/Blocks/blob/7dd3322cacf1def69c8307cd1f5bdbb60d553a2e/Model/Behavior/BlockSettingBehavior.php#L32-L36

プラグイン独自の値も指定できます。
https://github.com/NetCommons3/Blogs/blob/8fe786edae05c6466ee8ca4a2cb49601ca4454bc/Model/BlogSetting.php#L52

### BlockSettingデータの取得

BlockSettingBehavior::getBlockSetting() で取得します。データが無ければ、新規作成データを取得します
https://github.com/NetCommons3/Blocks/blob/7dd3322cacf1def69c8307cd1f5bdbb60d553a2e/Model/Behavior/BlockSettingBehavior.php#L154

### BlockSettingデータの保存

beforeValidate(), beforeSave()で自動的に行います。
https://github.com/NetCommons3/Blocks/blob/7dd3322cacf1def69c8307cd1f5bdbb60d553a2e/Model/Behavior/BlockSettingBehavior.php#L84
https://github.com/NetCommons3/Blocks/blob/7dd3322cacf1def69c8307cd1f5bdbb60d553a2e/Model/Behavior/BlockSettingBehavior.php#L96

### BlockSettingデータの初期値

DBに持ちます。
マイグレーションで各プラグイン毎の初期値をセットします。
https://github.com/NetCommons3/Blogs/blob/953d31ec4fe577f13d8bef9363a3f51b5718ba14/Config/Migration/003_block_setting_records.php

作成後にマイグレーションを実行します。

例）Blogsプラグイン
```
$ cd /var/www/app/app/Plugin/Blogs
$ /var/www/app/app/Console/cake Migrations.migration run -c master -i master -p Blogs

003   ←入力してEnter
```

※ 例外として、use_workflow, use_applovalは初期値を持つ費用はないです。
Room.need_approval（ルーム承認する）によって、値が決まるためです。
そのため、BlockSettingBehaviorのsettingでuse_workflow, use_applovalだけのプラググインは、このマイグレーションは不要です。

例）Linksプラグイン - BlockSettingBehaviorのsettingは、use_workflowだけ。マイグレーションに初期値ファイルなし
https://github.com/NetCommons3/Links/blob/4146a035b5247c60d232bd966ba399ce95630418/Model/LinkSetting.php#L44-L46
https://github.com/NetCommons3/Links/tree/4146a035b5247c60d232bd966ba399ce95630418/Config/Migration

## テスト参考

### テストデータ

BlockSettingFixture を継承して作成できます。
$pluginKeyに、各プラグインのキーを設定します。

例）Linksプラグイン
https://github.com/NetCommons3/Links/blob/4146a035b5247c60d232bd966ba399ce95630418/Test/Fixture/BlockSettingForLinkFixture.php#L24

テストデータの値を任意に変更したい場合は、$records をオーバーライトします。

例）Blogsプラグイン
https://github.com/NetCommons3/Blogs/blob/8fe786edae05c6466ee8ca4a2cb49601ca4454bc/Test/Fixture/BlockSettingForBlogFixture.php#L45

### BlockSettingBehaviorのfind

BlockSettingBehaviorのfind等で、下記Currentの値を参照しています。
テスト実行前にCurrentに値をセットしてください。

```php
		Current::write('Plugin.key', $this->plugin); // find条件
		Current::write('Block.key', 'block_1'); // find条件
		Current::write('Language.id', '2'); // find条件
		Current::write('Room.need_approval', '1'); //ルーム承認する。これによって、use_workflow, use_applovalの値変わる
```
https://github.com/NetCommons3/Blogs/blob/953d31ec4fe577f13d8bef9363a3f51b5718ba14/Test/Case/Model/BlogSetting/GetBlogSettingTest.php#L68-L71

### saveの例外テスト

BlockSettingBehaviorのsaveMany()で例外を出す事で実現できます。
https://github.com/NetCommons3/Blogs/blob/8fe786edae05c6466ee8ca4a2cb49601ca4454bc/Test/Case/Model/BlogSetting/SaveBlogSettingTest.php#L130

