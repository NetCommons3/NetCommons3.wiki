formのsubmitを連続されないように処理しています。

https://github.com/NetCommons3/NetCommons/blob/master/webroot/js/base.js
```
$scope.submit = function($event) {
  if ($scope.sending) {
    $event.preventDefault();
  }
  $scope.sending = true;
};
```

<br>
また、ボタン要素に対しても、disabledクラスが設定されるよう定義しています。
```
<button class="btn btn-primary btn-workflow" name="save_1" ng-class="{disabled: sending}" type="submit">決定</button>
```
ng-class="{disabled: sending}"の定義で、$scope.sendingがtrueになると、class属性にdisabledが追加されます。<br>
　注） disabledセレクタ―(Bootstrap)は見た目だけの制御なので、実際にはクリックイベント発生します。

共通機能で提供しているボタンやリンクを使用する場合は制御処理が組み込まれていますが、
独自のlinkやsubmit処理を実装する場合は組み込んでください。
