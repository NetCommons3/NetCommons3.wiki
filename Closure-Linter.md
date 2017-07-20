### Closure Linterの使い方

https://developers.google.com/closure/utilities/docs/linter_howto

### チェックコマンド

```
gjslint --strict --max_line_length 100 -x jquery.js,jquery.cookie.js,js_debug_toolbar.js,travis.karma.conf.js,my.karma.conf.js
```
TravisCIテストで実行しているコマンドを参考にしました。

### 参考
https://github.com/NetCommons3/NetCommons3/blob/master/tools/build/plugins/cakephp/travis/main.sh
