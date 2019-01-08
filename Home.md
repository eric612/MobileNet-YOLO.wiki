# MobileNet-YOLO

The purpose of this project was provide a platform which can change backbone easily. So I select the caffe framework and write down my training history here.

Enjoy it

## Build
1. Install [dependency](https://github.com/eric612/MobileNet-YOLO/wiki/Install-dependency)
2. Following below command
```
> git clone https://github.com/eric612/MobileNet-YOLO.git 
> cd $MobileNet-YOLO_root/
> mkdir build`
> cd build
> cmake ..
> make -j4
> make pycaffe
```

## Run demo 
```
> cd $caffe_root/
> sh demo_yolo_lite.sh
```

## Training
Download [lmdb](https://drive.google.com/open?id=19pBP1NwomDvm43xxgDaRuj_X4KubwuCZ)

Unzip into $caffe_root/ 

Please check the path exist 

"$caffe_root\examples\VOC0712\VOC0712_trainval_lmdb"

"$caffe_root\examples\VOC0712\VOC0712_test_lmdb"

Download [pre-trained weights](https://drive.google.com/open?id=1Xd_Baq1fbjNne_1DAJnR3-RoZ73x4QX_), and save at $caffe_root\models\MobileNet

```
> cd $caffe_root/
> sh train_yolov3_lite.sh
```
### Train your own dataset

[How to create lmdb](https://github.com/eric612/MobileNet-YOLO/issues/24)

[Parameter-tuning](https://github.com/eric612/MobileNet-YOLO/wiki/Training-param-tuning)

[Generate anchors to increase performance](https://github.com/AlexeyAB/darknet/blob/master/scripts/gen_anchors.py)

[An example python code to generate yolo prototxt](https://github.com/eric612/MnasNet-caffe/blob/master/testnet.py)

### YOLOv3-Tiny

See issue [#16](https://github.com/eric612/MobileNet-YOLO/issues/36)

### Edge computing

[ncnn,tensortRT,jetson tx 2](https://github.com/eric612/MobileNet-YOLO/wiki/Edge-computing) , ... , my collection link

### Issue

[Subtract and normalize](https://github.com/eric612/MobileNet-YOLO/wiki/Subtract-and-normalize)

Here has some issue which I'm not sure my implement was correct , if you have answers , please let me know

1. Multiple resolution training : inference at resolution 608 do not get good accuracy
2. Prefetch problem : In order to implement multiple resolution training , I fixed the prefetch count = 1, this may decrease training efficiency and make some bugs when use multiple gpu. (If I have time , I will fix this bugs)