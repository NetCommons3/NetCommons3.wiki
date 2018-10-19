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

最新のPHP_CodeSnifferでは自動修正コマンド phpcbf があるけど、バージョンが古く(1.4.x)コマンドがないため利用できない。<br>
https://github.com/NetCommons3/NetCommons3/blob/master/composer.json#L26
>        "cakephp/cakephp-codesniffer":  "~1.0@stable",
↓<br>
cakephpのコード規約 1.x<br>
https://github.com/cakephp/cakephp-codesniffer/blob/1.x/composer.json#L21
>        "squizlabs/php_codesniffer": "^1.4.0"
↓<br>
php_codesniffer 1.4.x<br>
https://github.com/squizlabs/PHP_CodeSniffer/tree/1.4.8/scripts

phpcbfない。<br>
<br>
phpcbfが追加されたのは、2.x系からのようです。<br>
https://github.com/squizlabs/PHP_CodeSniffer/tree/2.0.0/scripts

cakephpのコード規約 2.xの最新とればいけそう。<br>
https://github.com/cakephp/cakephp-codesniffer/blob/2.4.0/composer.json

composer.jsonを見直すなら。<br>
https://github.com/NetCommons3/NetCommons3/blob/master/composer.json#L26
```
        "cakephp/cakephp-codesniffer":  "~1.0@stable",
↓
        "cakephp/cakephp-codesniffer":  "~2.0@stable",
か
        "cakephp/cakephp-codesniffer":  "2.*@stable",
に見直し
```

参考：cakephpのcomposer.json<br>
https://github.com/cakephp/cakephp/blob/2.x/composer.json#L29
>		"cakephp/cakephp-codesniffer": "^1.0.0"

composer.jsonのバージョン指定<br>
http://blog.a-way-out.net/blog/2015/06/19/composer-version-tilde-and-caret/
```
^1.1	1.1.0以上、2.0.0未満
~0.3	0.3.0以上、1.0.0未満
```
いずれissueに移動