動画変換に必要

### ffmpag インストール確認

```
$ ffmpeg -version
The program 'ffmpeg' is currently not installed.  You can install it by typing:
sudo apt-get install libav-tools
```

### 指示通り libav-tools をインストール

```
$ sudo apt-get install libav-tools
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following extra packages will be installed:
  libavcodec53 libavdevice53 libavfilter2 libavformat53 libavutil51 libcaca0
  libdc1394-22 libgsm1 libjack-jackd2-0 libpostproc52 libraw1394-11
  libsamplerate0 libschroedinger-1.0-0 libsdl1.2debian libspeex1 libswscale2
  libtheora0 libva1 libvpx1
Suggested packages:
  jackd2 libraw1394-doc speex
The following NEW packages will be installed:
  libav-tools libavcodec53 libavdevice53 libavfilter2 libavformat53
  libavutil51 libcaca0 libdc1394-22 libgsm1 libjack-jackd2-0 libpostproc52
  libraw1394-11 libsamplerate0 libschroedinger-1.0-0 libsdl1.2debian libspeex1
  libswscale2 libtheora0 libva1 libvpx1
0 upgraded, 20 newly installed, 0 to remove and 155 not upgraded.
Need to get 7,479 kB of archives.
After this operation, 17.9 MB of additional disk space will be used.
Do you want to continue [Y/n]? Y
Get:1 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libavutil51 amd64 4:0.8.17-0ubuntu0.12.04.1 [62.1 kB]
Get:2 http://jp.archive.ubuntu.com/ubuntu/ precise/main libgsm1 amd64 1.0.13-3 [29.3 kB]
Get:3 http://jp.archive.ubuntu.com/ubuntu/ precise/main libschroedinger-1.0-0 amd64 1.0.11-1 [287 kB]
Get:4 http://jp.archive.ubuntu.com/ubuntu/ precise/main libspeex1 amd64 1.2~rc1-3ubuntu2 [57.5 kB]
Get:5 http://jp.archive.ubuntu.com/ubuntu/ precise/main libtheora0 amd64 1.1.1+dfsg.1-3ubuntu2 [363 kB]
Get:6 http://jp.archive.ubuntu.com/ubuntu/ precise/main libva1 amd64 1.0.15-4 [38.7 kB]
Get:7 http://jp.archive.ubuntu.com/ubuntu/ precise/main libvpx1 amd64 1.0.0-1 [269 kB]
Get:8 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libavcodec53 amd64 4:0.8.17-0ubuntu0.12.04.1 [2,922 kB]
Get:9 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libavformat53 amd64 4:0.8.17-0ubuntu0.12.04.1 [498 kB]
Get:10 http://jp.archive.ubuntu.com/ubuntu/ precise/main libraw1394-11 amd64 2.0.7-1ubuntu1 [33.9 kB]
Get:11 http://jp.archive.ubuntu.com/ubuntu/ precise/main libdc1394-22 amd64 2.2.0-2 [89.5 kB]
Get:12 http://jp.archive.ubuntu.com/ubuntu/ precise/main libsamplerate0 amd64 0.1.8-4 [1,341 kB]
Get:13 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libjack-jackd2-0 amd64 1.9.8~dfsg.1-1ubuntu2 [165 kB]
Get:14 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libavdevice53 amd64 4:0.8.17-0ubuntu0.12.04.1 [29.2 kB]
Get:15 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libswscale2 amd64 4:0.8.17-0ubuntu0.12.04.1 [92.3 kB]
Get:16 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libavfilter2 amd64 4:0.8.17-0ubuntu0.12.04.1 [80.6 kB]
Get:17 http://jp.archive.ubuntu.com/ubuntu/ precise/main libcaca0 amd64 0.99.beta17-2.1ubuntu2 [246 kB]
Get:18 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libpostproc52 amd64 4:0.8.17-0ubuntu0.12.04.1 [63.5 kB]
Get:19 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libsdl1.2debian amd64 1.2.14-6.4ubuntu3.1 [197 kB]
Get:20 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/main libav-tools amd64 4:0.8.17-0ubuntu0.12.04.1 [614 kB]
Fetched 7,479 kB in 5s (1,447 kB/s)
Selecting previously unselected package libavutil51.
(Reading database ... 147692 files and directories currently installed.)
Unpacking libavutil51 (from .../libavutil51_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Selecting previously unselected package libgsm1.
Unpacking libgsm1 (from .../libgsm1_1.0.13-3_amd64.deb) ...
Selecting previously unselected package libschroedinger-1.0-0.
Unpacking libschroedinger-1.0-0 (from .../libschroedinger-1.0-0_1.0.11-1_amd64.deb) ...
Selecting previously unselected package libspeex1.
Unpacking libspeex1 (from .../libspeex1_1.2~rc1-3ubuntu2_amd64.deb) ...
Selecting previously unselected package libtheora0.
Unpacking libtheora0 (from .../libtheora0_1.1.1+dfsg.1-3ubuntu2_amd64.deb) ...
Selecting previously unselected package libva1.
Unpacking libva1 (from .../libva1_1.0.15-4_amd64.deb) ...
Selecting previously unselected package libvpx1.
Unpacking libvpx1 (from .../libvpx1_1.0.0-1_amd64.deb) ...
Selecting previously unselected package libavcodec53.
Unpacking libavcodec53 (from .../libavcodec53_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Selecting previously unselected package libavformat53.
Unpacking libavformat53 (from .../libavformat53_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Selecting previously unselected package libraw1394-11.
Unpacking libraw1394-11 (from .../libraw1394-11_2.0.7-1ubuntu1_amd64.deb) ...
Selecting previously unselected package libdc1394-22.
Unpacking libdc1394-22 (from .../libdc1394-22_2.2.0-2_amd64.deb) ...
Selecting previously unselected package libsamplerate0.
Unpacking libsamplerate0 (from .../libsamplerate0_0.1.8-4_amd64.deb) ...
Selecting previously unselected package libjack-jackd2-0.
Unpacking libjack-jackd2-0 (from .../libjack-jackd2-0_1.9.8~dfsg.1-1ubuntu2_amd64.deb) ...
Selecting previously unselected package libavdevice53.
Unpacking libavdevice53 (from .../libavdevice53_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Selecting previously unselected package libswscale2.
Unpacking libswscale2 (from .../libswscale2_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Selecting previously unselected package libavfilter2.
Unpacking libavfilter2 (from .../libavfilter2_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Selecting previously unselected package libcaca0.
Unpacking libcaca0 (from .../libcaca0_0.99.beta17-2.1ubuntu2_amd64.deb) ...
Selecting previously unselected package libpostproc52.
Unpacking libpostproc52 (from .../libpostproc52_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Selecting previously unselected package libsdl1.2debian.
Unpacking libsdl1.2debian (from .../libsdl1.2debian_1.2.14-6.4ubuntu3.1_amd64.deb) ...
Selecting previously unselected package libav-tools.
Unpacking libav-tools (from .../libav-tools_4%3a0.8.17-0ubuntu0.12.04.1_amd64.deb) ...
Processing triggers for man-db ...
Setting up libavutil51 (4:0.8.17-0ubuntu0.12.04.1) ...
Setting up libgsm1 (1.0.13-3) ...
Setting up libschroedinger-1.0-0 (1.0.11-1) ...
Setting up libspeex1 (1.2~rc1-3ubuntu2) ...
Setting up libtheora0 (1.1.1+dfsg.1-3ubuntu2) ...
Setting up libva1 (1.0.15-4) ...
Setting up libvpx1 (1.0.0-1) ...
Setting up libavcodec53 (4:0.8.17-0ubuntu0.12.04.1) ...
Setting up libavformat53 (4:0.8.17-0ubuntu0.12.04.1) ...
Setting up libraw1394-11 (2.0.7-1ubuntu1) ...
Setting up libdc1394-22 (2.2.0-2) ...
Setting up libsamplerate0 (0.1.8-4) ...
Setting up libjack-jackd2-0 (1.9.8~dfsg.1-1ubuntu2) ...
Setting up libavdevice53 (4:0.8.17-0ubuntu0.12.04.1) ...
Setting up libswscale2 (4:0.8.17-0ubuntu0.12.04.1) ...
Setting up libavfilter2 (4:0.8.17-0ubuntu0.12.04.1) ...
Setting up libcaca0 (0.99.beta17-2.1ubuntu2) ...
Setting up libpostproc52 (4:0.8.17-0ubuntu0.12.04.1) ...
Setting up libsdl1.2debian (1.2.14-6.4ubuntu3.1) ...
Setting up libav-tools (4:0.8.17-0ubuntu0.12.04.1) ...
Processing triggers for libc-bin ...
ldconfig deferred processing now taking place
```

### 再度ffmpag インストール確認

```
$ ffmpeg -version
ffmpeg version 0.8.17-4:0.8.17-0ubuntu0.12.04.1, Copyright (c) 2000-2014 the Libav developers
  built on Mar 16 2015 13:26:50 with gcc 4.6.3
The ffmpeg program is only provided for script compatibility and will be removed
in a future release. It has been deprecated in the Libav project to allow for
incompatible command line syntax improvements in its replacement called avconv
(see Changelog for details). Please use avconv instead.
ffmpeg 0.8.17-4:0.8.17-0ubuntu0.12.04.1
libavutil    51. 22. 3 / 51. 22. 3
libavcodec   53. 35. 0 / 53. 35. 0
libavformat  53. 21. 1 / 53. 21. 1
libavdevice  53.  2. 0 / 53.  2. 0
libavfilter   2. 15. 0 /  2. 15. 0
libswscale    2.  1. 0 /  2.  1. 0
libpostproc  52.  0. 0 / 52.  0. 0
```

### 機械翻訳

```
The ffmpeg program is only provided for script compatibility and will be removed
in a future release. It has been deprecated in the Libav project to allow for
incompatible command line syntax improvements in its replacement called avconv
(see Changelog for details). Please use avconv instead.
```

```
ffmpegのプログラムは、スクリプトの互換性のために提供されて削除されます
将来のリリースで。これは、を可能にするのLibavプロジェクトで推奨されていません
その代替と呼ばれるはavconvでの互換性のないコマンドラインの構文の改善
（詳細については、変更履歴を参照してください）。代わりにはavconv使用してください。
```

### What's Libav project, avconv

http://ja.wikipedia.org/wiki/FFmpeg#.E8.A7.A3.E8.AA.AC

* ffmpeg 本家
* Libav  forkしたffmpeg。Ubuntuはこっち。avconv に名称を切り替える作業を進めているみたい。

## エラー対応

ffmpegコマンドと同様に、avconvコマンドで代用できる。
機械翻訳は、avconvコマンドを使ってねと勧めていたみたい。
その為、avconv　の箇所は　ffmpeg　と読み替えてもOK。

### エラー：Unknown encoder 'libx264'

```
$ avconv -y -i /var/www/html/movies/original/MOV_test_movie.MOV -acodec libmp3lame -ab 128k -ar 44100 -ac 2 -vcodec libx264 -r 30 -b 500k MOV_test_movie.mp4
avconv version 0.8.17-4:0.8.17-0ubuntu0.12.04.1, Copyright (c) 2000-2014 the Libav developers
  built on Mar 16 2015 13:26:50 with gcc 4.6.3
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from '/var/www/html/movies/original/MOV_test_movie.MOV':
  Metadata:
    major_brand     : qt
    minor_version   : 537331968
    compatible_brands: qt  CAEP
    creation_time   : 2013-09-01 10:50:08
  Duration: 00:00:08.50, start: 0.000000, bitrate: 10611 kb/s
    Stream #0.0(eng): Video: h264 (Constrained Baseline), yuvj420p, 640x480, 9903 kb/s, 30 fps, 30 tbr, 3k tbn, 6k tbc
    Metadata:
      creation_time   : 2013-09-01 10:50:08
    Stream #0.1(eng): Audio: pcm_s16le, 44100 Hz, mono, s16, 705 kb/s
    Metadata:
      creation_time   : 2013-09-01 10:50:08
Unknown encoder 'libx264'
```

### 対応

上記だけだと、h264にエンコードできなかった。

`$ sudo apt-get install libavcodec-extra-53` したら解消した。
以下詳細

### 対応詳細

#### 参考URL

▼ how can i use libx264 in avconv?
http://ubuntuforums.org/showthread.php?t=2005629

#### 環境

Ubuntu 12.04 LTS (GNU/Linux 3.2.0-23-generic x86_64)

#### 有効なコーデック確認

```
$ avconv -codecs | grep "264"
avconv version 0.8.17-4:0.8.17-0ubuntu0.12.04.1, Copyright (c) 2000-2014 the Libav developers
  built on Mar 16 2015 13:26:50 with gcc 4.6.3
 D V D  h264            H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
 D V D  h264_vdpau      H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10 (VDPAU acceleration)
```

#### コーデックインストール

```
$ sudo apt-get install libavcodec-extra-53
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following package was automatically installed and is no longer required:
  libffms2-2
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  libavutil-extra-51 libdirac-encoder0 libmp3lame0 libopenjpeg2 libvo-aacenc0 libvo-amrwbenc0 libxvidcore4
Suggested packages:
  libfaad0
The following packages will be REMOVED:
  libavcodec53 libavutil51
The following NEW packages will be installed:
  libavcodec-extra-53 libavutil-extra-51 libdirac-encoder0 libmp3lame0 libopenjpeg2 libvo-aacenc0 libvo-amrwbenc0 libxvidcore4
0 upgraded, 8 newly installed, 2 to remove and 155 not upgraded.
Need to get 3,932 kB of archives.
After this operation, 2,426 kB of additional disk space will be used.
Do you want to continue [Y/n]? Y
Get:1 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/universe libavutil-extra-51 amd64 4:0.8.17ubuntu0.12.04.1 [66.8 kB]
Get:2 http://jp.archive.ubuntu.com/ubuntu/ precise/universe libdirac-encoder0 amd64 1.0.2-4build1 [243 kB]
Get:3 http://jp.archive.ubuntu.com/ubuntu/ precise/universe libmp3lame0 amd64 3.99.3+repack1-1 [178 kB]
Get:4 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/universe libopenjpeg2 amd64 1.3+dfsg-4+squeeze2build0.12.04.1 [72.8 kB]
Get:5 http://jp.archive.ubuntu.com/ubuntu/ precise/universe libvo-aacenc0 amd64 0.1.1-2 [74.8 kB]
Get:6 http://jp.archive.ubuntu.com/ubuntu/ precise/universe libvo-amrwbenc0 amd64 0.1.1-2 [68.4 kB]
Get:7 http://jp.archive.ubuntu.com/ubuntu/ precise/universe libxvidcore4 amd64 2:1.3.2-6 [291 kB]
Get:8 http://jp.archive.ubuntu.com/ubuntu/ precise-updates/universe libavcodec-extra-53 amd64 4:0.8.17ubuntu0.12.04.1 [2,937 kB]
Fetched 3,932 kB in 2s (1,697 kB/s)
dpkg: libavutil51: dependency problems, but removing anyway as you requested:
 libpostproc52 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libpostproc52 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libpostproc52 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libpostproc52 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavformat53 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavformat53 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavformat53 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavformat53 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavfilter2 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavfilter2 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavfilter2 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavfilter2 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavdevice53 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavdevice53 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavdevice53 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavdevice53 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libswscale2 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libswscale2 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libswscale2 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libswscale2 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libffms2-2 depends on libavutil51 (>= 4:0.8-1~) | libavutil-extra-51 (>= 4:0.8-1~); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libav-tools depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libav-tools depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libav-tools depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libav-tools depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavcodec53 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavcodec53 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavcodec53 depends on libavutil51 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavutil-extra-51 (>= 4:0.8.17); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
 libavcodec53 depends on libavutil51 (<< 4:0.8.17-99) | libavutil-extra-51 (<< 4:0.8.17.99); however:
  Package libavutil51 is to be removed.
  Package libavutil-extra-51 is not installed.
(Reading database ... 147928 files and directories currently installed.)
Removing libavutil51 ...
Processing triggers for libc-bin ...
ldconfig deferred processing now taking place
Selecting previously unselected package libavutil-extra-51.
(Reading database ... 147921 files and directories currently installed.)
Unpacking libavutil-extra-51 (from .../libavutil-extra-51_4%3a0.8.17ubuntu0.12.04.1_amd64.deb) ...
Setting up libavutil-extra-51 (4:0.8.17ubuntu0.12.04.1) ...
Processing triggers for libc-bin ...
ldconfig deferred processing now taking place
Selecting previously unselected package libdirac-encoder0.
(Reading database ... 147928 files and directories currently installed.)
Unpacking libdirac-encoder0 (from .../libdirac-encoder0_1.0.2-4build1_amd64.deb) ...
Selecting previously unselected package libmp3lame0.
Unpacking libmp3lame0 (from .../libmp3lame0_3.99.3+repack1-1_amd64.deb) ...
Selecting previously unselected package libopenjpeg2.
Unpacking libopenjpeg2 (from .../libopenjpeg2_1.3+dfsg-4+squeeze2build0.12.04.1_amd64.deb) ...
Selecting previously unselected package libvo-aacenc0.
Unpacking libvo-aacenc0 (from .../libvo-aacenc0_0.1.1-2_amd64.deb) ...
Selecting previously unselected package libvo-amrwbenc0.
Unpacking libvo-amrwbenc0 (from .../libvo-amrwbenc0_0.1.1-2_amd64.deb) ...
Selecting previously unselected package libxvidcore4.
Unpacking libxvidcore4 (from .../libxvidcore4_2%3a1.3.2-6_amd64.deb) ...
dpkg: libavcodec53: dependency problems, but removing anyway as you requested:
 libavformat53 depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavformat53 depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavformat53 depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavformat53 depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavfilter2 depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavfilter2 depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavfilter2 depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavfilter2 depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavdevice53 depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavdevice53 depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavdevice53 depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libavdevice53 depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libffms2-2 depends on libavcodec53 (>= 4:0.8-1~) | libavcodec-extra-53 (>= 4:0.8-1~); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libav-tools depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libav-tools depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libav-tools depends on libavcodec53 (>= 4:0.8.17-0ubuntu0.12.04.1) | libavcodec-extra-53 (>= 4:0.8.17); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
 libav-tools depends on libavcodec53 (<< 4:0.8.17-99) | libavcodec-extra-53 (<< 4:0.8.17.99); however:
  Package libavcodec53 is to be removed.
  Package libavcodec-extra-53 is not installed.
(Reading database ... 147958 files and directories currently installed.)
Removing libavcodec53 ...
Processing triggers for libc-bin ...
ldconfig deferred processing now taking place
Selecting previously unselected package libavcodec-extra-53.
(Reading database ... 147950 files and directories currently installed.)
Unpacking libavcodec-extra-53 (from .../libavcodec-extra-53_4%3a0.8.17ubuntu0.12.04.1_amd64.deb) ...
Setting up libdirac-encoder0 (1.0.2-4build1) ...
Setting up libmp3lame0 (3.99.3+repack1-1) ...
Setting up libopenjpeg2 (1.3+dfsg-4+squeeze2build0.12.04.1) ...
Setting up libvo-aacenc0 (0.1.1-2) ...
Setting up libvo-amrwbenc0 (0.1.1-2) ...
Setting up libxvidcore4 (2:1.3.2-6) ...
Setting up libavcodec-extra-53 (4:0.8.17ubuntu0.12.04.1) ...
Processing triggers for libc-bin ...
ldconfig deferred processing now taking place
```

#### 有効なコーデック再確認

```
$ avconv -codecs | grep "264"
avconv version 0.8.17-4:0.8.17-0ubuntu0.12.04.1, Copyright (c) 2000-2014 the Libav developers
  built on Mar 16 2015 13:26:50 with gcc 4.6.3
 D V D  h264            H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
 D V D  h264_vdpau      H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10 (VDPAU acceleration)
  EV    libx264         libx264 H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
```

#### エンコード

```
$ avconv -y -i /var/www/html/movies/original/MOV_test_movie.MOV -acodec libmp3lame -ab 128k -ar 44100 -ac 2 -vcodec libx264 -r 30 -b 500k MOV_test_movie.mp4
avconv version 0.8.17-4:0.8.17-0ubuntu0.12.04.1, Copyright (c) 2000-2014 the Libav developers
  built on Mar 16 2015 13:26:50 with gcc 4.6.3
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from '/var/www/html/movies/original/MOV_test_movie.MOV':
  Metadata:
    major_brand     : qt
    minor_version   : 537331968
    compatible_brands: qt  CAEP
    creation_time   : 2013-09-01 10:50:08
  Duration: 00:00:08.50, start: 0.000000, bitrate: 10611 kb/s
    Stream #0.0(eng): Video: h264 (Constrained Baseline), yuvj420p, 640x480, 9903 kb/s, 30 fps, 30 tbr, 3k tbn, 6k tbc
    Metadata:
      creation_time   : 2013-09-01 10:50:08
    Stream #0.1(eng): Audio: pcm_s16le, 44100 Hz, mono, s16, 705 kb/s
    Metadata:
      creation_time   : 2013-09-01 10:50:08
[buffer @ 0xd1dbe0] w:640 h:480 pixfmt:yuvj420p
[libx264 @ 0xd17c00] using cpu capabilities: MMX2 SSE2Fast SSSE3 FastShuffle Cache64
[libx264 @ 0xd17c00] profile Main, level 3.0
[libx264 @ 0xd17c00] 264 - core 120 r2151 a3f4407 - H.264/MPEG-4 AVC codec - Copyleft 2003-2011 - http://www.videolan.org/x264.html - options: cabac=1 ref=3 deblock=1:0:0 analyse=0x1:0x111 me=hex subme=7 psy=1 psy_rd=1.00:0.00 mixed_ref=0 me_range=16 chroma_me=1 trellis=1 8x8dct=0 cqm=0 deadzone=21,11 fast_pskip=1 chroma_qp_offset=-2 threads=3 sliced_threads=0 nr=0 decimate=1 interlaced=0 bluray_compat=0 constrained_intra=0 bframes=3 b_pyramid=0 b_adapt=1 b_bias=0 direct=1 weightb=0 open_gop=1 weightp=2 keyint=250 keyint_min=25 scenecut=40 intra_refresh=0 rc_lookahead=40 rc=abr mbtree=1 bitrate=500 ratetol=1.0 qcomp=0.60 qpmin=0 qpmax=69 qpstep=4 ip_ratio=1.25 aq=1:1.00
Output #0, mp4, to 'MOV_test_movie.mp4':
  Metadata:
    major_brand     : qt
    minor_version   : 537331968
    compatible_brands: qt  CAEP
    creation_time   : 2013-09-01 10:50:08
    encoder         : Lavf53.21.1
    Stream #0.0(eng): Video: libx264, yuvj420p, 640x480, q=-1--1, 500 kb/s, 30 tbn, 30 tbc
    Metadata:
      creation_time   : 2013-09-01 10:50:08
    Stream #0.1(eng): Audio: libmp3lame, 44100 Hz, 2 channels, s16, 500 kb/s
    Metadata:
      creation_time   : 2013-09-01 10:50:08
Stream mapping:
  Stream #0:0 -> #0:0 (h264 -> libx264)
  Stream #0:1 -> #0:1 (pcm_s16le -> libmp3lame)
Press ctrl-c to stop encoding
frame=  255 fps= 68 q=-1.0 Lsize=     848kB time=8.47 bitrate= 820.5kbits/s
video:507kB audio:334kB global headers:0kB muxing overhead 0.918715%
[libx264 @ 0xd17c00] frame I:2     Avg QP:31.58  size: 10464
[libx264 @ 0xd17c00] frame P:131   Avg QP:31.64  size:  3104
[libx264 @ 0xd17c00] frame B:122   Avg QP:34.94  size:   742
[libx264 @ 0xd17c00] consecutive B-frames:  5.5% 91.0%  3.5%  0.0%
[libx264 @ 0xd17c00] mb I  I16..4: 31.0%  0.0% 69.0%
[libx264 @ 0xd17c00] mb P  I16..4:  1.6%  0.0%  2.3%  P16..4: 54.7%  6.0%  3.0%  0.0%  0.0%    skip:32.4%
[libx264 @ 0xd17c00] mb B  I16..4:  0.1%  0.0%  0.0%  B16..8: 37.7%  0.9%  0.1%  direct: 0.5%  skip:60.6%  L0:34.8% L1:63.7% BI: 1.5%
[libx264 @ 0xd17c00] final ratefactor: 28.22
[libx264 @ 0xd17c00] coded y,uvDC,uvAC intra: 56.7% 51.8% 5.0% inter: 8.8% 11.2% 0.0%
[libx264 @ 0xd17c00] i16 v,h,dc,p: 19% 23% 24% 35%
[libx264 @ 0xd17c00] i4 v,h,dc,ddl,ddr,vr,hd,vl,hu: 19% 15% 25%  6% 10%  8%  8%  4%  3%
[libx264 @ 0xd17c00] i8c dc,h,v,p: 65% 15% 15%  5%
[libx264 @ 0xd17c00] Weighted P-Frames: Y:20.6% UV:1.5%
[libx264 @ 0xd17c00] ref P L0: 64.0% 21.5%  9.2%  4.7%  0.6%
[libx264 @ 0xd17c00] ref B L0: 93.1%  6.9%
[libx264 @ 0xd17c00] kb/s:487.57
```

これで動画変換できた。