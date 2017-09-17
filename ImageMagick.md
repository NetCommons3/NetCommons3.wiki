## ImageMagickインストール

### CentOS7

```
# yum install ImageMagick ImageMagick-devel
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