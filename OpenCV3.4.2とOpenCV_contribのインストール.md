## ビルド

### cmakeのオプション
```
$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=OFF -D WITH_FFMPEG=OFF -D WITH_CUDA=OFF -D BUILD_opencv_xfeatures2d=OFF -D OPENCV_EXTRA_MODULES_PATH=<path>/opencv_contrib-3.4.2/modules ..
```
「opencv_xfeatures2dが無い」とエラーを吐かれた．実際にソースを探しても存在しなかったため，設定をOFFにしている（デフォルトではON）．  
GPGPU環境がある場合はCUDAの設定をONにしてみるのも良いと思う．

### make
```
$ make
$ sudo make install
```