PHPMDを利用しています。
PHPMDを実行し、エラーがない状態でコミットしてください。
#### 実行例
```
$ cd /var/www/app/app
$ ../vendors/bin/phpmd ./Plugin/プラグイン名/  text /etc/phpmd/rules.xml
```

#### 参考
[PHPMD](http://phpmd.org/about.html)<br>
[PHPMDルール](http://phpmd.org/rules/index.html)<br>
[PHPMDでドキュメント化されていないルール](http://qiita.com/RyujiAMANO/items/9c5a80f2a00d228dc683)<br>

### rules.xml
https://github.com/NetCommons3/chef_boilerplate_php/blob/master/files/default/build/cakephp/phpmd/rules.xml