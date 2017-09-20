## ImageMagickインストール

### CentOS7

```
# yum install ImageMagick ImageMagick-devel gcc
# pecl install imagick
```


##### php.iniに追加設定

ini新規作成

```
# vi /etc/php.d/imagick.ini
```

```
extension=imagick.so
```

##### apache再起動

```
# apachectl configtest
# systemctl restart httpd
```

##### 参考リンク

http://qiita.com/machio77777/items/2fc2ddba63353c378b3e
