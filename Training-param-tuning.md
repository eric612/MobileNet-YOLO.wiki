# Training param in prototxt

There has two types data augmentation method for different application

https://github.com/eric612/MobileNet-YOLO/issues/29

##  Training and testing with keep aspect ratio

* Set preprocessing resize mode to "FIT_LARGE_SIZE_AND_PAD"
* Remove all expand param 
* Inference use "FIT_LARGE_SIZE_AND_PAD" resize

##  Training and testing with adaptive aspect ratio

* Set preprocessing resize mode to "WARP"
* Expand param set to {VOC:4.0 , COCO:1.5 , ...}
* Inference use "WARP" resize