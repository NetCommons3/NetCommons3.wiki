アクションへのアクセス制限を行う。  
何もオプション記述がないと全許可  
ゲストにはindex, viewが許可されてる  
アクセス制限したい場合次のように  
```
'NetCommons.Permission' => array(
			//アクセスの権限
			'allow' => array(
				'edit' => 'content_editable',
			),
		),
```

https://github.com/NetCommons3/NetCommons3Docs/blob/master/phpdocMd/PermissionComponent.md