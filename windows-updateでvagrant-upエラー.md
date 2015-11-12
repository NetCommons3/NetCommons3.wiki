windows update後vagrant upで下記エラーが発生することがあります。
2015.11.12に発生しました。（対象の更新プログラムは不明）
```
The guest machine entered an invalid state while waiting for it
to boot. Valid states are 'starting, running'. The machine is in the
'poweroff' state. Please verify everything is configured
properly and try again.

If the provider you're using has a GUI that comes with it,
it is often helpful to open that and watch the machine, since the
GUI often has more helpful error messages than Vagrant can retrieve.
For example, if you're using VirtualBox, run `vagrant up` while the
VirtualBox GUI is open.
```

VirtualBoxから直接起動しようとしても下記エラーになります。
```
仮想マシン"XXXXX(仮想マシン名)"のセッションを開けませんでした。

The virtual machine 'XXXXX(仮想マシン名)' has terminated unexpectedly during startup with exit code 1.

終了コード : E_FAIL (0x80004005)
コンポーネント: Machine
インターフェース: IMachine {XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}
```

検索すると以下がヒットしました。<br>
http://qiita.com/yusuke-k/items/e1cedaa421be4de25e33

VirtualBoxのVersionが関係ありそうなので、4.3.30→4.3.32にアップデートしたところ直りました。
