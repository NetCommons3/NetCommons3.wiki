bowerはnpmコマンドを使ってインストールするため、まずnpmコマンドを使えるようにする。

### Node.jsインストール

Node.jsを入れて、 npmコマンドを使えるようにする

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

### Node.jsインストール(CentOS7)でエラーになった時の対応

#### エラーメッセージ

```
$ sudo yum install nodejs

エラー: パッケージ: 1:nodejs-6.11.1-1.el7.x86_64 (epel)
             要求: http-parser >= 2.7.0
エラー: パッケージ: 1:nodejs-6.11.1-1.el7.x86_64 (epel)
             要求: libhttp_parser.so.2()(64bit)
```

#### 対応

```
$ sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/http-parser/2.7.1/3.el7/x86_64/http-parser-2.7.1-3.el7.x86_64.rpm
$ sudo yum install nodejs
```

情報元：https://bugs.centos.org/view.php?id=13669&nbn=1

