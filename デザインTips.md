
デザイン上、未ログインの時は画面上部の黒いバー（`<nav>`タグ）を表示したくない時、  
新しいテーマを作成して、cssをオーバーライトする事で、黒いバーを消す事ができます。

未ログイン、ログイン済みで`<header>`,`<body>`タグに設定される、空のCSSがいれ変わります。

### 空のCSS

この空のCSSがあることにより、新しいテーマでCSSのオーバーライトが可能です。

* `<header>`タグのcss class
  * 未ログイン：`nc-system-header-nologgedin`
  * ログイン済み：`nc-system-header-loggedin`

* `<body>`タグのcss class
  * 未ログイン：`body-nologgedin`
  * ログイン済み：`body-loggedin`

### 新しいテーマのCSS例

```css
/* 未ログイン時はシステムヘッダーを非表示にする
---------------------------------------------------------------------*/
header.nc-system-header-nologgedin {
	display: none;
}
body.body-nologgedin {
	padding-top: 0;
}
```

### link

 * https://github.com/NetCommons3/NetCommons/commit/95def41e6549b6a33e6fb7566c76e7d4ba4b10d0  
 * https://github.com/NetCommons3/Pages/commit/fa20729077b236e3d3e5b0ab8ba52f9c81bf002f
 * [修正したテーマの反映方法](修正したテーマの反映方法)
