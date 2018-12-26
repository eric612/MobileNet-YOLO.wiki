### install opencv dependency
```
	$ sudo apt-get install build-essential
	$ sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
	$ sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```
### install opencv

	download opencv-3.3.1 from web

```
	$ cd opencv-3.3.1
	$ mkdir build
	$ cd build
	$ cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
	$ make -j8
	$ sudo make install
```

### install caffe dependency
```
	$ sudo apt-get install libatlas-base-dev libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler libboost-all-dev libgflags-dev libgoogle-glog-dev liblmdb-dev libyaml-dev
	$ sudo apt-get install python-numpy python-setuptools python-pip cython python-skimage python-protobuf
	$ sudo pip install easydict PyYAML
```
