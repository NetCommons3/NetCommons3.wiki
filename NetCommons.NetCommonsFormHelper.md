create  
Formの開始タグを作成する。  
基本的にCakeのForm->createと同じ使い方。  
ただし、optionパラメータにnovalidate, ng-submitを指定しないで呼び出すようにする。  
指定しなければ、自動的にNetCommonsに合わせたオプションが設定される。  
プラグインによってはこれら２つのパラメータ設定を無効にしたい場合は意図的に設定すること。  
（ng-keydownでEnterキーで自動的にSubmitする動作のガードをここに追加できないか  
基本的にNetCommonsFormの場合にはFrame.id, Block.idのhidden-inputがつくのではないのか？

https://github.com/NetCommons3/NetCommons3Docs/blob/master/phpdocMd/NetCommonsFormHelper.md