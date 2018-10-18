## 想定している環境

|||
|:--:|:--:|
|Ubuntu|16.04LTS|
|kernel|Linux ubuntu 4.15.0-34-generic|
|C++|C++14|
|コンパイラ|g++5.4.0|
|cmake|cmake3.12.2|

clang++にてOpenCVのビルドを行った場合，大量のエラーに見舞われたため諦めた．

## 1, OpenCV3.4.2とOpenCV_contribのソースをダウンロード

### 準備

```
$ sudo apt-get update
$ sudo apt-get upgrade
```

```
$ sudo apt-get install build-essential
$ sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
$ sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```

```
$ cd 
$ mkdir Sources
$ cd ./Sources
```

### ソースのダウンロード
gitからcloneするか，下記のリンクから`wget`などでダウンロードするも良し．

[opencv-3.4.2](https://github.com/opencv/opencv/releases/tag/3.4.2)  
[opencv_contrib-3.4.2](https://github.com/opencv/opencv_contrib/releases/tag/3.4.2)


## 2, ビルド

### cmakeのオプション
```
$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=OFF -D WITH_FFMPEG=OFF -D WITH_CUDA=OFF -D BUILD_opencv_xfeatures2d=OFF -D OPENCV_EXTRA_MODULES_PATH=<path>/opencv_contrib-3.4.2/modules ..
```
「opencv_xfeatures2dが無い」とエラーを吐かれた．実際にソースを探しても存在しなかったため，設定をOFFにしている（デフォルトではON）．  
GPGPU環境がある場合はCUDAの設定をONにしてみるのも良いと思う．

GPGPU環境の場合

```
cmake -D WITH_OPENGL=ON -D WITH_V4L=ON -D CMAKE_BUILD_TYPE=RELEASE -D ENABLE_PRECOMPILED_HEADERS=OFF -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=OFF -D WITH_FFMPEG=OFF -D WITH_CUDA=ON -D BUILD_opencv_xfeatures2d=OFF -D OPENCV_EXTRA_MODULES_PATH=/home/kawa/Source/opencv_contrib-3.4.2/modules ..
```

### make
```
$ make
$ sudo make install
```