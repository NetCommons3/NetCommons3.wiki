### bool値（使う・使わない等）

tinyint(1)	例：use_unlike 

### status（一時保存、承認待ち等）

int(4)

⇒ tinyint(2)を使いたい所だけど、cake マイグレーションの制約で tinyint(2)はintに変換されてしまうため。
