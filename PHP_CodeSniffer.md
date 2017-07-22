### チェックコマンド

```
phpcs -p --extensions=php,ctp --standard=./vendors/cakephp/cakephp-codesniffer/CakePHP,tools/build/app/phpcs/NetCommons --ignore=Config/Schema
```
TravisCIテストで実行しているコマンドを参考にしました。

### 参考
https://github.com/NetCommons3/NetCommons3/blob/master/tools/build/plugins/cakephp/travis/main.sh
