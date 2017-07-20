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

### 開発ツール

| 依存管理ツール | 概要 |
|---|---|
|composer|PHPの依存管理ツール|
|bower|JavaScript等の依存管理ツール|

| チェッカ等 | 概要 |
|---|---|
|[PHPUnit](https://github.com/NetCommons3/NetCommons3/wiki/単体テスト)|テストコードによるユニットテスト|
|PHP_CodeSniffer|phpコーディング規約チェッカ|
|[PHPMD](https://github.com/NetCommons3/NetCommons3/wiki/PHPMDの利用)　|一般的なコーディング作法のチェッカ|
|PHPCPD|コピペディテクタ|
|phpDocumentor2|ソースコードからドキュメント生成|
|Closure Linter|JavaScriptコーディング規約チェッカ|

| 開発ツール | 概要 |
|---|---|
|[MySQL Workbench](https://github.com/NetCommons3/NetCommons3/wiki/MySQLWorkbenchでDB参照)|DB参照, ERD参照|

### 外部サービス

| 外部サービス | 概要 |
|---|---|
|Packagist|composerのメインリポジトリ|
|TravisCI|Githubと連動したテスト実行|
|Coverall|TravisCIと連動したカバレッジ表示|
|VersionEye|Githubと連動した古い利用ライブラリのチェック|

## 開発ルール
* [開発ルール](https://github.com/NetCommons3/NetCommons3/wiki/開発ルール)
    * [Issuesの利用](https://github.com/NetCommons3/NetCommons3/wiki/Issuesの利用)
    * [レビュールール](https://github.com/NetCommons3/NetCommons3/wiki/レビュールール)
    * [DB定義の決め](https://github.com/NetCommons3/NetCommons3/wiki/DB定義の決め)
* チェッカ等
    * PHP_CodeSniffer
    * [PHPMD](https://github.com/NetCommons3/NetCommons3/wiki/PHPMDの利用)
    * PHPCPD
    * phpDocumentor2
    * [Closure Linter](https://github.com/NetCommons3/NetCommons3/wiki/Closure-Linter)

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

### 全プラグインのphpdoc
* [AccessCounters](https://netcommons3.github.io/NetCommons3Docs/phpdoc/AccessCounters/)
* [Announcements](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Announcements/)
* [Auth](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Auth/)
* [AuthGeneral](https://netcommons3.github.io/NetCommons3Docs/phpdoc/AuthGeneral/)
* [AuthorizationKeys](https://netcommons3.github.io/NetCommons3Docs/phpdoc/AuthorizationKeys/)
* [Bbses](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Bbses/)
* [Blocks](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blocks/)
* [Blogs](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Blogs/)
* [Boxes](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Boxes/)
* [Cabinets](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Cabinets/)
* [Calendars](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Calendars/)
* [Categories](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Categories/)
* [CircularNotices](https://netcommons3.github.io/NetCommons3Docs/phpdoc/CircularNotices/)
* [CommunitySpace](https://netcommons3.github.io/NetCommons3Docs/phpdoc/CommunitySpace/)
* [Containers](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Containers/)
* [ContentComments](https://netcommons3.github.io/NetCommons3Docs/phpdoc/ContentComments/)
* [ControlPanel](https://netcommons3.github.io/NetCommons3Docs/phpdoc/ControlPanel/)
* [DataTypes](https://netcommons3.github.io/NetCommons3Docs/phpdoc/DataTypes/)
* [Edumap](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Edumap/)
* [Faqs](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Faqs/)
* [Files](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Files/)
* [Frames](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Frames/)
* [Groups](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Groups/)
* [Holidays](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Holidays/)
* [Iframes](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Iframes/)
* [Install](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Install/)
* [Likes](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Likes/)
* [M17n](https://netcommons3.github.io/NetCommons3Docs/phpdoc/M17n/)
* [Mails](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Mails/)
* [Menus](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Menus/)
* [NetCommons](https://netcommons3.github.io/NetCommons3Docs/phpdoc/NetCommons/)
* [Notifications](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Notifications/)
* [Pages](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Pages/)
* [PluginManager](https://netcommons3.github.io/NetCommons3Docs/phpdoc/PluginManager/)
* [PrivateSpace](https://netcommons3.github.io/NetCommons3Docs/phpdoc/PrivateSpace/)
* [PublicSpace](https://netcommons3.github.io/NetCommons3Docs/phpdoc/PublicSpace/)
* [Questionnaires](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Questionnaires/)
* [Quizzes](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Quizzes/)
* [Registrations](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Registrations/)
* [Roles](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Roles/)
* [RoomSpace](https://netcommons3.github.io/NetCommons3Docs/phpdoc/RoomSpace/)
* [Rooms](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Rooms/)
* [RssReaders](https://netcommons3.github.io/NetCommons3Docs/phpdoc/RssReaders/)
* [Search](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Search/)
* [SearchBoxes](https://netcommons3.github.io/NetCommons3Docs/phpdoc/SearchBoxes/)
* [Searches](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Searches/)
* [SiteManager](https://netcommons3.github.io/NetCommons3Docs/phpdoc/SiteManager/)
* [SystemManager](https://netcommons3.github.io/NetCommons3Docs/phpdoc/SystemManager/)
* [Tags](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Tags/)
* [ThemeSettings](https://netcommons3.github.io/NetCommons3Docs/phpdoc/ThemeSettings/)
* [Topics](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Topics/)
* [UserAttributes](https://netcommons3.github.io/NetCommons3Docs/phpdoc/UserAttributes/)
* [UserManager](https://netcommons3.github.io/NetCommons3Docs/phpdoc/UserManager/)
* [UserRoles](https://netcommons3.github.io/NetCommons3Docs/phpdoc/UserRoles/)
* [Users](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Users/)
* [Videos](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Videos/)
* [VisualCaptcha](https://netcommons3.github.io/NetCommons3Docs/phpdoc/VisualCaptcha/)
* [Workflow](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Workflow/)
* [Wysiwyg](https://netcommons3.github.io/NetCommons3Docs/phpdoc/Wysiwyg/)

## Tips
* Vagrant
  * [windows-updateでvagrant-upエラー](https://github.com/NetCommons3/NetCommons3/wiki/windows-updateでvagrant-upエラー)
  * [VagrantとVBoxの関係が切れた](https://github.com/NetCommons3/NetCommons3/wiki/VagrantとVBoxの関係が切れた)
  * [vagrant up でAuthentication failure. Retrying...](https://github.com/NetCommons3/NetCommons3/wiki/vagrant up でAuthentication failure. Retrying...)
  * [Vagrantで作成したUbuntu環境の各種バージョン](https://github.com/NetCommons3/NetCommons3/wiki/Vagrantで作成したUbuntu環境の各種バージョン)
* [コーディングTips](https://github.com/NetCommons3/NetCommons3/wiki/コーディングTips)
* [NetCommonsプラグイン開発Tips](https://github.com/NetCommons3/NetCommons3/wiki/NetCommonsプラグイン開発Tips)
* [recursiveの正しい理解CakePHP(外部リンク)](http://www.cpa-lab.com/tech/081)
* [GitHubのファイルサイズ制限](https://github.com/NetCommons3/NetCommons3/wiki/GitHubのファイルサイズ制限)
* [GitHubカンニング・ペーパー - GitやGitHubの隠された機能やよく知られていない機能の一覧(外部リンク)](https://github.com/tiimgreen/github-cheat-sheet/blob/master/README.ja.md)
* [composerとbowerのバージョニング](https://github.com/NetCommons3/NetCommons3/wiki/composerとbowerのバージョニング)
* [travisテストを早くなる、sudo false対応](https://github.com/NetCommons3/NetCommons3/issues/706)
* 動画
  * [ffmpag for Ubuntu 12.04 LTS インストール手順](https://github.com/NetCommons3/NetCommons3/wiki/ffmpag for Ubuntu 12.04 LTS インストール手順)
  * [ffmpag最新版をほぼ全自動ビルドしてインストール。Ubuntu, CentOS対応(外部リンク)](http://www.jifu-labo.net/2015/09/ffmpeg_build/)
  * [（編集長以上が使える）ダウンロードリンクを使用しないカスタマイズ](https://github.com/NetCommons3/Videos/blob/e504a75e4d92caaadff15bcffe8581d8459bc573/Controller/VideosController.php#L40)
 
## 用語集
* ボックス
* フレーム
* ブロック

## プラグインチュートリアル（優先度低）