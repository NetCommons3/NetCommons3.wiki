### チェックコマンド

```
phpcs -p --extensions=php,ctp --standard=.
```
TravisCIテストで実行しているコマンドを参考にしました。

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

PHP_CodeSniffeを新しくして自動修正コマンド phpcbf使いたい
https://github.com/NetCommons3/NetCommons3/issues/1356
