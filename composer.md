composerとは、PHPの依存管理ツールです。php版のyum, apt-getみたいなものです。

利用すると、phpライブラリのバージョンアップに伴う入れ替えが楽々です。

* [インストール(Linux)](#インストール(Linux))
* [Composerのメインリポジトリ](#Composerのメインリポジトリ)
* [ファイル説明](#ファイル説明)
* [コマンド](#コマンド)

### インストールコマンド(Linux)

https://getcomposer.org/download/

> ```
> php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
> php composer-setup.php
> php -r "unlink('composer-setup.php');"
> ```

#### php.ini allow_url_fopen=0の時はこちら

```
php -d allow_url_fopen=1 -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -d allow_url_fopen=1 composer-setup.php
php -r "unlink('composer-setup.php');"
```

#### php.iniの設定によってダウンロードできない時の対応

phpコマンドの`-d`オプションを利用する

##### エラーメッセージ

```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
PHP Warning:  copy(): https:// wrapper is disabled in the server configuration by allow_url_fopen=0 in Command line code on line 1
PHP Warning:  copy(https://getcomposer.org/installer): failed to open stream: no suitable wrapper could be found in Command line code on line 1
```

##### 対応

```
php -d allow_url_fopen=1 -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```

### Composerのメインリポジトリ

ComposerのメインリポジトリはPackagistです。<br>
netcommons3も登録してあります。https://packagist.org/packages/netcommons/<br>
`composer install`や`composer update`をすると、Packagistを見て該当バージョンをダウンロードしてきます。<br>

### ファイル説明

* composer.json：composerの定義ファイル。これを基にダウンロードしてくる
* composer.lock：composerでダウンロードしたバージョンを記録したファイル。これを共有することで、プロジェクトのメンバーと同一バージョンをそろえる事ができる

#### NetCommons3の定義ファイル

* https://github.com/NetCommons3/NetCommons3/blob/master/composer.json
* https://github.com/NetCommons3/NetCommons3/blob/master/composer.lock

### コマンド

##### // composer.jsonに記載されている内容、もしくはcomposer.lockに記載されている内容に従って、パッケージをインストールします
```
$ composer install
```

通常こっち。githubからリリースされた最新バージョンを取得します。

##### // composer.lockを無視してパッケージをcomposer.jsonを元にインストールします。 
```
$ composer update
```

githubからまだリリースに含まれていない最新ソースを取得します。
