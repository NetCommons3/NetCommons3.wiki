### メールのcron設定

未来日メールやリマインダーを送るためには、cron設定が必要です。<br />
設定しない場合、未来日メールやリマインダーは送りません。<br />

#### 設定例 - ubuntsu12.04LTS

/etc/crontab
```
# nc3 reminder mail
*/5 *	* * *	apache	cd /var/www/html/nc3/app && Console/cake Mails.mailSend
```

参考URL: http://book.cakephp.org/2.0/ja/console-and-shells/cron-jobs.html