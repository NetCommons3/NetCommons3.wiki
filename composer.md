composerとは、PHPの依存管理ツールです。php版のyum, apt-getみたいなものです。

利用すると、phpライブラリのバージョンアップに伴う入れ替えが楽々です。

* [インストール](#インストール)
* [Composerのメインリポジトリ](#Composerのメインリポジトリ)
* [ファイル説明](#ファイル説明)
* [コマンド](#コマンド)
* [Topic](#topic)

NetCommos3をcomposerでインストールは[こちら](NetCommos3をcomposerでインストール)

## インストール

### Windows

Manual DownloadのLatest Snapshotで`composer.phar`をダウンロードして配置

https://getcomposer.org/download/

### Linux

コマンドでインストール。コマンドはリンク先を参照

https://getcomposer.org/download/

#### php.ini allow_url_fopen=0の時は、下記2行を-dオプションでphp_iniの値を指定する

```
php -d allow_url_fopen=1 -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === 'ハッシュ値はcomposerのバージョン変わるたびに変わるので、https://getcomposer.org/download/を見てね') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php -d allow_url_fopen=1 composer-setup.php
php -r "unlink('composer-setup.php');"
```
#### エラー対応
##### php.iniの設定によってダウンロードできない時の対応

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

## Composerのメインリポジトリ

ComposerのメインリポジトリはPackagistです。<br>
netcommons3も登録してあります。https://packagist.org/packages/netcommons/<br>
`composer install`や`composer update`をすると、Packagistを見て該当バージョンをダウンロードしてきます。<br>

## ファイル説明

* composer.json：composerの定義ファイル。これを基にダウンロードしてくる
* composer.lock：composerでダウンロードしたバージョンを記録したファイル。これを共有することで、プロジェクトのメンバーと同一バージョンをそろえる事ができる

#### NetCommons3の定義ファイル

* https://github.com/NetCommons3/NetCommons3/blob/master/composer.json
* https://github.com/NetCommons3/NetCommons3/blob/master/composer.lock

## コマンド

##### // composer.jsonに記載されている内容、もしくはcomposer.lockに記載されている内容に従って、パッケージをインストールします
githubから最新のリリースバージョンを取得します。
```
$ php composer.phar install
```


##### // composer.jsonに記載されている内容で、本番運用で開発ライブラリ不要の時は`--no-dev`付ける
本番運用ならこっち。開発ライブラリ（phpunit）とか入れないバージョン
```
$ php -d allow_url_fopen=1 composer.phar install --no-dev
```

##### // composer.lockを無視してcomposer.jsonを元にパッケージをインストールします。 
開発者はこっち。githubからまだリリースに含まれていない最新ソースを取得します。`.git`も取得します
```
$ php composer.phar update --prefer-source
```

##### // パッケージを後から追加する
`php composer.phar install`した後から、追加でパッケージを追加したい場合に使います。
```
$ php composer.phar require netcommons/nc2-to-nc3
```

##### // パッケージを後から追加する（本番運用）
本番運用で開発ライブラリ不要の時は`--update-no-dev`付ける。  
`--update-no-dev`でも開発ライブラリが原因で下記エラーを無視したい場合は、`--ignore-platform-reqs`付ける。
```
$ php composer.phar require --update-no-dev --ignore-platform-reqs netcommons/nc2-to-nc3
```

###### エラー
```
  Problem 1
    - Installation request for phpunit/phpunit (locked at 5.7.22, required as *@stable) -> satisfiable by phpunit/phpunit[5.7.22].
    - phpunit/phpunit 5.7.22 requires php ^5.6 || ^7.0 -> your PHP version (5.4.16) does not satisfy that requirement.
```

###### link  
https://getcomposer.org/doc/03-cli.md#install  
https://getcomposer.org/doc/03-cli.md#require

## Topic

### composerとbowerのバージョニング

[composerとbowerのバージョニング](https://github.com/NetCommons3/NetCommons3/wiki/composerとbowerのバージョニング)
