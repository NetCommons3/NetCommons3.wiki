https://github.com/NetCommons3/NetCommons3/issues/146
より転記

```
bower.jsonで使用するJavaScriptのバージョンを管理しています。

チルダ(~)指定である程度のバージョンアップに追従しようとしていたのですが、
composerのチルダとbowerのチルダの意味が違っていたため、JavaScriptのバージョンがあまり上がってないです。
統一されてないんですねぇ。。。。
```
### 参考
https://github.com/composer/semver/issues/14

constraint | composer | npm | same
-- | -- | -- | --
~1 | >=1.0.0 <2.0.0 | >=1.0.0 <2.0.0 | ✅
~1.2 | >=1.2.0 <2.0.0 | >=1.2.0 <1.3.0 | ❌
~1.2.3 | >=1.2.3 <1.3.0 | >=1.2.3 <1.3.0 | ✅

### 例）
```
composer.jsonで「~1.2」と書くと、「>=1.2.0 <2.0.0」の範囲までなのに、
bower.jsonで「~1.2」と書いても、「>=1.2.0 <1.3.0」の範囲までしかならない。
なので、誤解を招かないようにbower.jsonでは、「>=」の方が良いと思われる。
```




### composer対象バージョン確認サイト

https://semver.mwl.be/

入力例）<br />
https://semver.mwl.be/#?package=netcommons%2Fnetcommons3&version=%5E3.1&minimum-stability=stable
