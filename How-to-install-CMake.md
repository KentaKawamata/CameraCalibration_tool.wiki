`apt-get install cmake`で入るが，最新版をインストールしたい場合は直接ソースをビルドする．

## ソースのダウンロード
下のリンクから.tar.gzファイルをダウンロードする．

https://cmake.org/download/

ファイルの解凍
```
$ tar -zxvf <file_name>.tar.gz
```

## ソースのビルド
```
$ ./bootstrap
$ make
$ sudo make install
```

## 参考

https://cmake.org/install/