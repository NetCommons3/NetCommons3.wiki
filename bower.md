bowerとは、JavaScript等の依存管理ツール。JavaScript版のyum, apt-getみたいなものです。

JavaScriptライブラリのバージョンアップに伴う入れ替えが楽々です。

bowerはnpmコマンドを使ってインストールするため、まずnpmコマンドを使えるようにします。

* [Node.jsインストール](#Node.jsインストール)
* [bowerインストール](#bowerインストール)
* [bowerのメインリポジトリ](#bowerのメインリポジトリ)
* [ファイル説明](#ファイル説明)
* [コマンド](#コマンド)

### Node.jsインストール

Node.jsを入れて、 npmコマンドを使えるようにします

#### CentOS7

```
$ sudo yum install epel-release
$ sudo yum install nodejs
```

### bowerインストール

https://bower.io/#install-bower
> ```
> $ npm install -g bower
> ```

### エラー対応
#### (CentOS7)Node.jsインストールでエラーになった時の対応

##### エラーメッセージ

```
$ sudo yum install nodejs

エラー: パッケージ: 1:nodejs-6.11.1-1.el7.x86_64 (epel)
             要求: http-parser >= 2.7.0
エラー: パッケージ: 1:nodejs-6.11.1-1.el7.x86_64 (epel)
             要求: libhttp_parser.so.2()(64bit)
```

##### 対応

```
$ sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/http-parser/2.7.1/3.el7/x86_64/http-parser-2.7.1-3.el7.x86_64.rpm
$ sudo yum install nodejs
```

情報元：https://bugs.centos.org/view.php?id=13669&nbn=1

### bowerのメインリポジトリ

bowerのメインリポジトリはbowerサイトです。

使うリポジトリはここで検索できます。 https://bower.io/search/

`bower install`をすると、bowerサイトを見て該当バージョンをダウンロードしてきます。

### ファイル説明

* bower.json：定義ファイル。これを基にダウンロードしてくる
* .bowerrc：設定ファイル。指定したディレクトリにダウンロード等、設定できる

#### NetCommons3の定義ファイル

* https://github.com/NetCommons3/NetCommons3/blob/master/bower.json
* https://github.com/NetCommons3/NetCommons3/blob/master/.bowerrc

### コマンド

NetCommons3ではcomposerからbower コマンドを自動実行しているので、下記コマンドを使う機会はほぼないです。

##### // bower.jsonに記載されている内容に従って、パッケージをインストールします
```
$ bower install
```


