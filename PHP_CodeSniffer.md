### チェックコマンド

```
phpcs -p --extensions=php,ctp --standard=/var/www/html/nc3/vendors/cakephp/cakephp-codesniffer/CakePHP <チェックするファイル>
```
TravisCIテストで実行しているコマンドを参考にしました。

### コマンド例

NC3ドキュメントルート /var/www/appの場合
```
$ /var/www/app/vendors/squizlabs/php_codesniffer/scripts/phpcs -p --extensions=php,ctp --standard=/var/www/app/vendors/cakephp/cakephp-codesniffer/CakePHP /var/www/app/app/Plugin/Videos/Controller/VideosController.php
```

### 参考
https://github.com/NetCommons3/NetCommons3/blob/master/tools/build/plugins/cakephp/travis/main.sh

### phpcsコマンドの実体

phpcsのコマンドは、composerで開発ライブラリも一緒にダウンロードすると、付いてきます。
コマンドのパス例
```
/var/www/html/nc3/vendors/squizlabs/php_codesniffer/scripts/phpcs
```

### phpcsコマンドを使えるようにする

```
$ vi ~/.bash_profile

#PATH=$PATH:$HOME/bin
PATH=$PATH:$HOME/bin:/var/www/html/nc3/vendors/bin

$ source ~/.bash_profile
```

### memo 

* PHP_CodeSniffeを新しくして自動修正コマンド phpcbf使いたい 
  * https://github.com/NetCommons3/NetCommons3/issues/1356
* PHP Code Snifferを使ってCakePHPのコーディング規約をチェックする 
  * https://tech.basicinc.jp/articles/9

