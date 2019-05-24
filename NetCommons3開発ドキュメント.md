このWikiはNetCommons3のプラグイン開発、ソースコード修正、拡張をするためのドキュメントです。

## NetCommons3の概要
* [ページ構造](https://github.com/NetCommons3/NetCommons3/wiki/ページ構造)
* ルーム
* グループ
* スペース
* ユーザー（会員）
* 権限

## 開発環境
* インフラ
    * Vagrant
    * Chef、Cookbook
    * Apache
    * PHP
    * Mysql
* フレームワーク
    * CakePHP2.x
    * AngularJS1.x
    * Bootstrap3.x　　　...デザインテンプレート

上記をふまえて[システム要件](https://github.com/NetCommons3/NetCommons3/wiki/システム要件)にまとめました

### 開発ツール

| 依存管理ツール | 概要 |
|---|---|
|[composer](https://github.com/NetCommons3/NetCommons3/wiki/composer)|PHPの依存管理ツール|
|[bower](https://github.com/NetCommons3/NetCommons3/wiki/bower)|JavaScript等の依存管理ツール|

| チェッカ等 | 概要 |
|---|---|
|[PHPUnit](https://github.com/NetCommons3/NetCommons3/wiki/単体テスト)|テストコードによるユニットテスト|
|[PHP_CodeSniffer](https://github.com/NetCommons3/NetCommons3/wiki/PHP_CodeSniffer)|phpコーディング規約チェッカ|
|[PHPMD](https://github.com/NetCommons3/NetCommons3/wiki/PHPMDの利用)　|一般的なコーディング作法のチェッカ|
|PHPCPD|コピペディテクタ|
|phpDocumentor2|ソースコードからドキュメント生成|
|[Closure Linter](https://github.com/NetCommons3/NetCommons3/wiki/Closure-Linter)|JavaScriptコーディング規約チェッカ|

| 開発ツール | 概要 |
|---|---|
|[MySQL Workbench](https://github.com/NetCommons3/NetCommons3/wiki/MySQLWorkbenchでDB参照)|DB参照, ERD参照|

### 外部サービス

| 外部サービス | 概要 |
|---|---|
|[Packagist（外部リンク）](https://packagist.org/packages/netcommons/)|composerのメインリポジトリ|
|[TravisCI（外部リンク）](https://travis-ci.org/NetCommons3)|Githubと連動したテスト実行|
|[Coverall（外部リンク）](https://coveralls.io/github/NetCommons3)|TravisCIと連動したカバレッジ表示|
|VersionEye|Githubと連動した古い利用ライブラリのチェック|

## 開発ルール
* [開発ルール](https://github.com/NetCommons3/NetCommons3/wiki/開発ルール)
    * [Issuesの利用](https://github.com/NetCommons3/NetCommons3/wiki/Issuesの利用)
    * [レビュールール](https://github.com/NetCommons3/NetCommons3/wiki/レビュールール)
    * [DB定義の決め](https://github.com/NetCommons3/NetCommons3/wiki/DB定義の決め)

## 単体テスト
* [単体テスト](https://github.com/NetCommons3/NetCommons3/wiki/単体テスト)


## リファレンス

### DB設計

* [ERD.png](https://github.com/NetCommons3/NetCommons3Docs/blob/gh-pages/sphinx/source/ERD/nc3ERD.png)
* [ERD.mwb](https://github.com/NetCommons3/NetCommons3Docs/blob/gh-pages/sphinx/source/ERD/nc3.mwb)
    * [ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/ERD.mwbの参照手順)
* [テーブル一覧](https://github.com/NetCommons3/NetCommons3/wiki/テーブル一覧)

### 補足説明

* [多言語対応について](https://github.com/NetCommons3/NetCommons3/wiki/多言語対応について)
* [バリデーションについて](https://github.com/NetCommons3/NetCommons3/wiki/バリデーションについて)
* [デバッグについて](https://github.com/NetCommons3/NetCommons3/wiki/デバッグ)
* [ページ制御](https://github.com/NetCommons3/NetCommons3/wiki/ページ制御)
* URL：BlockIdが付くとかをまとめる
* DB
    * [DBの日時](https://github.com/NetCommons3/NetCommons3/wiki/DBの日時)
    * [DefaultRolePermission](https://github.com/NetCommons3/NetCommons3/wiki/DefaultRolePermission)
* [連続Submitの制御](https://github.com/NetCommons3/NetCommons3/wiki/連続Submitの制御)
* [プラグイン一覧](https://github.com/NetCommons3/NetCommons3/wiki/プラグイン一覧)

### 共通プラグイン

* [ブロック処理（Blocksプラグイン）](https://github.com/NetCommons3/Blocks#blocks)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blocks/)
  * [blockSetting組み込み](https://github.com/NetCommons3/NetCommons3/wiki/blockSetting組み込み)
* [日時処理(Utility.NetCommonsTime)](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/NetCommonsTime.html)
* [画像認証(VisualCaptchaプラグイン)](https://github.com/NetCommons3/VisualCaptcha#visualcaptcha)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/VisualCaptcha/)
* [認証キー(AuthorizationKeysプラグイン)](https://github.com/NetCommons3/AuthorizationKeys#authorizationkeys)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/AuthorizationKeys/)
* [カテゴリー(Categoriesプラグイン)](https://github.com/NetCommons3/Categories#categories)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Categories/)
* [イイネ！ヤダネ！(Likesプラグイン)](https://github.com/NetCommons3/Likes#likes)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Likes/)
* [権限判定（NetCommons.PermissionComponent）](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/PermissionComponent.html)
* [ファイル処理（Filesプラグイン）](https://github.com/NetCommons3/Files)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Files/)
* [メール処理（Mailsプラグイン）](https://github.com/NetCommons3/Mails)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Mails/)
  * [メール組み込み](https://github.com/NetCommons3/NetCommons3/wiki/メール組み込み)
  * [自動セットする埋め込みタグ一覧](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Mails/classes/NetCommonsMailAssignTag.html)
  * [メールのcron設定](https://github.com/NetCommons3/NetCommons3/wiki/メールのcron設定)
  * [メール通知タイミング（外部リンク）](https://docs.google.com/spreadsheets/d/1CinNbVGHD7tYI1xY4id08PzhrGDQtoNTpWbzkNTdiKs/edit?usp=sharing)
* [コンテンツコメント（ContentCommentsプラグイン）](https://github.com/NetCommons3/ContentComments)
  * [phpdoc](https://netcommons3.github.io/NetCommons3Docs/phpdoc/ContentComments/)
  * [コンテンツコメント組み込み](https://github.com/NetCommons3/ContentComments#概要)

### 共通プラグイン詳細

* モデル
    * [スーパークラス(NetCommons.NetCommonsAppModel)](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/NetCommonsAppModel.html)
* ビヘイビア
    * [Blocks.BlockBehavior](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blocks/classes/BlockBehavior.html)
    * [Workflow.WorkflowCommentBehavior](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Workflow/classes/WorkflowCommentBehavior.html) [（Wiki）](https://github.com/NetCommons3/Workflow/wiki#%E6%89%BF%E8%AA%8D%E3%82%B3%E3%83%A1%E3%83%B3%E3%83%88%E3%83%AA%E3%82%B9%E3%83%88%E3%81%AE%E8%A1%A8%E7%A4%BAworkflowhelpercomments)
    * [Workflow.WorkflowBehavior](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Workflow/classes/WorkflowBehavior.html) [（Wiki）](https://github.com/NetCommons3/Workflow/wiki#ビヘイビア)
    * [Blocks.BlockRolePermissionBehavior](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blocks/classes/BlockRolePermissionBehavior.html)
    * [Likes.LikeBehavior](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Likes/classes/LikeBehavior.html)
    * [NetCommons.OriginalKeyBehavior](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/OriginalKeyBehavior.html) [（ソース）](https://github.com/NetCommons3/NetCommons/blob/master/Model/Behavior/OriginalKeyBehavior.php)

* コントローラー
* コンポーネント
    * [Workflow.WorkflowComponent](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Workflow/classes/WorkflowComponent.html) [（Wiki）](https://github.com/NetCommons3/Workflow/wiki#コンポーネント)
    * [NetCommons.NetCommonsComponent](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/NetCommonsComponent.html)
* ビュー
* ヘルパー
    * [Blocks.BlockTabsHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blocks/classes/BlockTabsHelper.html) [（Wiki）](https://github.com/NetCommons3/Blocks/wiki#タブ)
    * [Blocks.BlockRolePermissionFormHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blocks/classes/BlockRolePermissionFormHelper.html)
    * [Blocks.BlockFormHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blocks/classes/BlockFormHelper.html)
    * [Workflow.WorkflowHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Workflow/classes/WorkflowHelper.html)
    * [NetCommons.DisplayNumberHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/DisplayNumberHelper.html)
    * [NetCommons.BackToHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/BackToHelper.html)
    * [NetCommons.ButtonHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/ButtonHelper.html)
    * [NetCommons.NetCommonsFormHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/NetCommonsFormHelper.html) [（Wiki）](https://github.com/NetCommons3/NetCommons3/wiki/NetCommons.NetCommonsFormHelper)
    * [NetCommons.NetCommonsHtmlHelper](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/NetCommonsHtmlHelper.html)
    * [NetCommons.DateHelper 日時フォーマット用 ](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/DateHelper.html)
* エレメント
    * pager
* ライブラリ
    * [Utility.Current](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/Current.html) [（Wiki）](https://github.com/NetCommons3/NetCommons3/wiki/Utility.Current)
    * [Utility.CurrentFrame](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/CurrentFrame.html)
    * [Utility.CurrentPage](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/CurrentPage.html)
    * [Utility.NetCommonsUrl](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/classes/NetCommonsUrl.html)

## Tips

* [コーディングTips](コーディングTips)
* [NetCommonsプラグイン開発Tips](NetCommonsプラグイン開発Tips)
* [デザインTips](デザインTips)
* [既存のプラグインをコピーして新しいプラグインを作成する](既存のプラグインをコピーして新しいプラグインを作成する)
* [Let's Encrypt対応](Let's-Encrypt対応)
* [拡張プラグインのインストール・アンインストール](拡張プラグインのインストール・アンインストール)
* [NetCommonsで静的ページを追加](NetCommonsで静的ページを追加)
* [NetCommons3のサーバー環境php7.2対応策](NetCommons3のサーバー環境php7.2対応策)
* [NetCommons3テーマカスのタマイズ](NetCommons3テーマカスのタマイズ)
* [googleアナリスティクスのトラッキングコードの配置場所](googleアナリスティクスのトラッキングコードの配置場所)
* [fabicon変更方法](fabicon変更方法)
* [バックアップ・リストア方法](バックアップ・リストア方法方法)
* [内部リンクの方法](内部リンクの方法)

#### CakePHP
  * [recursiveの正しい理解CakePHP(外部リンク)](http://www.cpa-lab.com/tech/081)

#### GitHub
  * [GitHubのファイルサイズ制限](https://github.com/NetCommons3/NetCommons3/wiki/GitHubのファイルサイズ制限)
  * [GitHubカンニング・ペーパー - GitやGitHubの隠された機能やよく知られていない機能の一覧(外部リンク)](https://github.com/tiimgreen/github-cheat-sheet/blob/master/README.ja.md)

#### composerとbower
  * [composerとbowerのバージョニング](https://github.com/NetCommons3/NetCommons3/wiki/composerとbowerのバージョニング)
  * [NetCommos3をcomposerでインストール](https://github.com/NetCommons3/NetCommons3/wiki/NetCommos3をcomposerでインストール)

#### TravisCI
  * [travisテストを早くなる、sudo false対応](https://github.com/NetCommons3/NetCommons3/issues/706)
  * [travisテストの設定とそのShell](https://github.com/NetCommons3/NetCommons3/wiki/travisテストの設定とそのShell)

#### Vagrant
  * [windows-updateでvagrant-upエラー](https://github.com/NetCommons3/NetCommons3/wiki/windows-updateでvagrant-upエラー)
  * [VagrantとVBoxの関係が切れた](https://github.com/NetCommons3/NetCommons3/wiki/VagrantとVBoxの関係が切れた)
  * [vagrant up でAuthentication failure. Retrying...](https://github.com/NetCommons3/NetCommons3/wiki/ffmpag%20for%20Ubuntu%2012.04%20LTS%20%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%89%8B%E9%A0%86)
  * [Vagrantで作成したUbuntu環境の各種バージョン](https://github.com/NetCommons3/NetCommons3/wiki/Vagrantで作成したUbuntu環境の各種バージョン)

#### 動画
  * [ffmpag for Ubuntu 12.04 LTS インストール手順](https://github.com/NetCommons3/NetCommons3/wiki/ffmpag%20for%20Ubuntu%2012.04%20LTS%20%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%89%8B%E9%A0%86)
  * [ffmpag最新版をほぼ全自動ビルドしてインストール。Ubuntu, CentOS対応(外部リンク)](http://www.jifu-labo.net/2015/09/ffmpeg_build/)
  * [（編集長以上が使える）ダウンロードリンクを使用しないカスタマイズ](https://github.com/NetCommons3/Videos/blob/e504a75e4d92caaadff15bcffe8581d8459bc573/Controller/VideosController.php#L40)

#### テーマ
 * [修正したテーマの反映方法](修正したテーマの反映方法)

## 用語集
* ボックス
* フレーム
* ブロック

## プラグインチュートリアル（優先度低）