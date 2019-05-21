Netcommons 3 の サーバー PHP7.2以上の環境での対応 は、下記サイトを参考 した方がいいみたいです、　 （天野 龍司 さんの記事です）

https://qiita.com/RyujiAMANO/items/352fbea9eb31cea0e9a3

-------------------------------------------------------------

Object から CakeObjectへ書き換える
問題のファイルは、 app/Plugin/Migrations/Lib/CakeMigration.php なのでこのファイルの1箇所を書き換えればインストールできるようになります。

17行目

class CakeMigration extends Object {

↑ を ↓ に変更。

class CakeMigration extends CakeObject {