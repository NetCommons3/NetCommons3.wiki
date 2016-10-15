NetCommonsの開発ドキュメントWikiのメモです。

### ドキュメントルール
目次のページです。<br>
https://github.com/NetCommons3/NetCommons3/wiki/NetCommons3開発ドキュメント


NetCommons3の開発ルールは  
https://github.com/NetCommons3/NetCommons3/wiki/開発ルール

に追記していってください。
ページの内容が大きくなってきたら、分割します。

個別のプログラムファイル（Utirity.Currentなど）の情報は
クラス名のページを作成し記述してください。

phpdocの実行  
~~composerでevert/phpdoc-mdをインストールするとMD形式で出力できる。  
/var/www/app配下で実行。  
./app/Pluginの中身をループしてphpdoc 及び phpdocmd を実行。  
phpdoc の実行は./app配下、./app/Plugin/NetCommons配下、./app/Plugin/対象プラグイン配下から出力するように指定している。  
Migrationとかは実行後消した。  
　　→ifで判断しようと思ったが、1回作れば後はプラグイン単位で実行と思ってやめた。~~


~~`#!/bin/bash`~~

~~`for file in `ls -F ./app/Plugin/ | grep /`; do`~~  
~~`	./vendors/bin/phpdoc -d`~~  ~~`"./app/Controller/,./app/Lib/,./app/Locale/,./app/Model/,./app/Test/,./app/Vendor/,./app/View/,./app/Plugin/NetCommons/,./app/Plugin/$file"   -i "*/Config/*" -t ../docs/phpdocXml/$file --template="xml"`~~  
~~`	mkdir ../docs/phpdocMd/$file`~~  
~~`	./vendors/bin/phpdocmd ../docs/phpdocXml/${file}structure.xml ../docs/phpdocMd/$file`~~  
~~`done`~~  

HTMLの表示ができました！<br>
https://github.com/NetCommons3/NetCommons3/issues/121

### 使用画像と画像元ネタ

* NetCommons3Docsのページレイアウト画像と元ファイルは、NetCommons3/wikiに移動しました。
https://github.com/NetCommons3/NetCommons3/wiki/images/pagelayout/PageLayout001.png
https://github.com/NetCommons3/NetCommons3/wiki/images/pagelayout/PageLayout002.png
https://github.com/NetCommons3/NetCommons3/wiki/images/pagelayout/PageLayout003.png
https://github.com/NetCommons3/NetCommons3/wiki/resource/pagelayout/ページ構成画像元ネタ.pptx

* NetCommons3.wikiリポジトリは、下記でcloneできます。
```
$ git clone https://github.com/NetCommons3/NetCommons3.wiki.git
```



### wikiについて要調査
* Homeのページって絶対トップに来ちゃう？？
* タイトルに「-」が使えない。
* タイトルに「*」使うとCloneで文字化けする。
* 章立ての番号とリンク先ページタイトルを合わせるのが、大変そう  
　採番はやめる？？？  
    SideBarのPagesにある順番もローマ数字がアルファベットなのでそろわない。。。
　　→採番やめた