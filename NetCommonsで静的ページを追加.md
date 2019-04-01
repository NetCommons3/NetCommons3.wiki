### NetCommonsで静的ページを追加「app/webroot」

app/webroot配下に静的ページ(html等)を配置すると、静的ページが見れます。

#### 具体的な例
|項目|説明|
|-----|----|
|html配置場所| app/webroot/にlocation.html配置|
|URL | https://example.com/location.html|

#### 流れ

1. NC3にアクセス
1. .htaccessでapp/webrootを見に行く
1. app/webrootに該当ファイルがあれば表示、なければNC3トップ画面にリダイレクト表示される。

### 参考リンク

* NetCommons3はフレームワークにcakephpを使っているため、cakephpを解説しているウェブサイトが参考になります
  * http://raining.bear-life.com/cakephp/cakephpで静的ページを追加
