本文介绍在Linux下运行该程序需要进行的环境配置。要装的东西比较多，主要包括跟踪用的Caffe，轨迹预测用的Tensorflow（以后最好还是用同一个深度学习框架），OpenCV和Qt。在系统为Ubuntu16.04和显卡为GTX 1060的配置下亲测可用。

### CUDA+CuDNN

这部分主要参照[这篇文章](http://www.52nlp.cn/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E4%B8%BB%E6%9C%BA%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE-ubuntu-16-04-nvidia-gtx-1080-cuda-8)，只是部分的包安装了更新的版本。

更新源，参照上文
```
sudo cp sources.list sources.list.bak
sudo gedit sources.list
sudo apt-get update
```
安装nvidia驱动，版本号３７５
```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-375
sudo apt-get install mesa-common-dev
sudo apt-get install freeglut3-dev
```
官网下的runfile，CUDA版本号8.0，后面375对应驱动的版本号。运行
```
sudo mkdir /opt/temp
sudo sh '/home/ppb/Downloads/cuda_8.0.61_375.26_linux.run' --tmpdir=/opt/temp/
```
添加环境变量，参照上文
```
gedit ~/.bashrc
source ~/.bashrc
```
重启，测试是否安装成功
```
nvidia-smi
```
官网下CuDNN，解压进去
```
sudo cp include/cudnn.h /usr/local/cuda-8.0/include/
sudo cp lib64/* /usr/local/cuda-8.0/lib64/
```
### Caffe

这部分参考[官方文档](http://caffe.berkeleyvision.org/installation.html)。

装一些prerequisites，protobuf另外单独装。
```
sudo apt-get install autoconf automake libtool curl make g++ unzip
sudo apt-get install libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev
sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev
sudo apt-get install --no-install-recommends libboost-all-dev
sudo apt-get install libatlas-base-dev
```
从源码装ｐｒｏｔｏｂｕｆ。因为Caffe和Tensorflow都用到这个包，版本要保持一致，这里用[3.1.0](https://github.com/google/protobuf/archive/v3.1.0.tar.gz)，下下来解压进去
```
cd protobuf-3.1.0/
./autogen.sh 
./configure
make
make check
sudo make install
sudo ldconfig
```
装ｃａｆｆｅ。用的是自己改过源码的，在[这里](https://github.com/BrotherJing/caffe/tree/9c39740e605c3b5284254d47657faa0ca2dcfcc2)，应该在clone CNN_tabletennis的时候自动clone下来。先装caffe的python prerequisites
```
sudo apt-get install python-pip
cd python/
for req in $(cat requirements.txt); do pip install $req; done
```

> Update:
> 这里有个坑。。requirements里面有python版本的protobuf，可能不是3.1.0的

然后回到主目录，编译caffe，用cmake
```
mkdir build && cd build
cmake ..
make all -j8
make install
make runtest
```
最后环境变量加一下，官方文档应该有。。

### OpenCV+Qt
OpenCV版本是2.4.13，编译用cmake
```
sudo apt-get install build-essential
sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
cd opencv-2.4.13/
mkdir build && cd build
cmake -D CMAKE_BUILD_TYPE=Release-D WITH_QT=ON -D CMAKE_INSTALL_PREFIX=/usr/local ..
make -j8
sudo make install
```
Qt，官网下的runfile
```
chmod +x qt-unified-linux-x64-2.0.5-2-online.run 
./qt-unified-linux-x64-2.0.5-2-online.run 
```
最后还要加个环境变量`CMAKE_PREFIX_PATH`，指向包含bin和lib文件夹的目录，比如我这里的`/home/ppb/Qt/5.8/gcc_64`。如果没有，最后cmake会找不的Qt的组件。

### Tensorflow
直接按照[官方文档](https://www.tensorflow.org/install/install_linux)安装。我用的是v1.0版本。但我们的主程序是用C++写的，还需要安装Tensorflow的C++接口，参照[这个](https://github.com/cjweeks/tensorflow-cmake)。里面还讲了怎么装Eigen和Protobuf两个包。这两个我们都使用External方法，装在默认目录（/usr/local），这样Caffe也能找到Protobuf。

以上就是环境配置。最后按照每个repo里面的readme编译可执行文件然后运行。还有一些jupyter notebook也可以直接打开。

有的时候ubuntu原有的protobuf版本和我们的冲突，解决方法是把系统的备份一下，要用的时候再放回去。。如果不放回去，会导致gedit，terminal等应用打不开。。如果忘了放回去，可以`Ctrl+Alt+F1`进入纯命令行界面，再复制回去。
```
sudo find / -name libprotobuf*
sudo cp /usr/lib/x86_64-linux-gnu/libprotobuf* ~/bak/
sudo rm /usr/lib/x86_64-linux-gnu/libprotobuf*
```