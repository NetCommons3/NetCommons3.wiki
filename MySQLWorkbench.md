### MySQL Workbench インストール
MySQL Workbenchのインストールについては、[ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/ERD.mwbの参照手順) を参照してください。

### DB参照

MySQL Workbenchを起動して(+) を押下します。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-1.PNG)

DB接続情報を入力して「Store in Vault...」ボタンを押下します。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-2.PNG)

SSHのパスワードを入力します。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-3.PNG)

「Test Connection」ボタンを押下して接続できるか確認します。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-4.PNG)

接続成功しました。「OK」ボタンを押して設定を完了します。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-5.PNG)

さきほど入力したDB接続情報をダブルクリックします。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-6.PNG)

Tablesを開くとテーブル一覧が表示します。右クリック＞Select Rows - Limit 10000 を押下します。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-7.PNG)

Select結果が表示されました。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-8.PNG)

SQLを実行する場合、「雷」アイコンを押下します。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-10.PNG)

SCHEMASの下の入力欄に .(ドット)から入力してキーボード「Enter」を押すと、テーブル一覧等が絞り込みできます。
![ERD.mwbの参照手順](https://github.com/NetCommons3/NetCommons3/wiki/images/mysql_workbench/mysql_workbench_select1-9.PNG)
