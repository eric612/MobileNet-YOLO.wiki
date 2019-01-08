In caffe training , the image normalization step is (I-mean) * scale , where I is input image , and in my demo script is I*scale - mean. it can decrease some computation if input images are large. The little effect was show below 

[(I-mean)*scale](https://drive.google.com/file/d/1VCdVJV9G6v8vOt0oZs0QG2r0KhWdOFMX/view?usp=sharing)

[I*scale - mean](https://drive.google.com/open?id=1CWsnY74vQYZy2OTNmRexyHxEgXOzEAzy)