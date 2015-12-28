* PSRとの大きな違い  
    * ハードタブ  
    * 開始ブラケットは行末  
    * DocCommentは常に行頭から  



* DocComment  
    メソッドへのDocCommentでも必ず行頭から始める。<br>
    PHP StormのReformat Codeするとインデントされちゃうので、Reformat Codeしたらインデント削除必用。

    Cmd+R（置換）で Regxにチェック入れて  

    検索 ^\t+(/\*\*|\s\*)  
    置換 $1  

    すればDocCommentぽい行はインデント削除される。

