# Welcome to the MXNet-im2rec_tutorial wiki!

* * 这个简单的例子主要介绍了如何在 mxnet 中使用 im2rec 来进行mx.image.ImageIter and ImageDetIter操作，并且介绍了如何使用im2rec制作自己的图像检测数据集。OK，开始吧，首先请准备好im2rec。

**this simple tutorial will introduce how to use im2rec for mx.image.ImageIter and ImageDetIter and how to use im2rec for COCO DataSet**
ok let's start but prepare your im2rec first
https://github.com/apache/incubator-mxnet/blob/master/tools/im2rec.py

this simple tutorial will introduce how to use im2rec for mx.image.ImageIter and ImageDetIter and how to use im2rec for COCO DataSet ok let's start but prepare your im2rec first https://github.com/apache/incubator-mxnet/blob/master/tools/im2rec.py

学完目标检测之后一直想要用自己的数据跑一下模型看看，结果被im2rec坑了好久，看了网上的一些帖子，又回头看了一下源码，终于算是搞懂了。在这里写一下自己遇到的那些坑。

im2rec.py可以实现两种功能，一是制作相应的lst，而是制作rec文件。
不管对于图片分类还是目标识别问题，均可以通过lst（通过ImageDetIter()中的path_imglist读取）和rec（通过ImageDetIter()中的path_reclist和path_idxlist读取）读取文件。