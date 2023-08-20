# DL-Theory-Practice

DL-Theory-Practice会尝试用尽可能统一的框架去实现不同的深度学习算法，目前主要会包括图像分类、GAN、目标检测、语义分割、Image-to-Image等。DL-Theory-Practice最大的特点是允许开发者仅通过配置文件可以实现非常丰富的网络定义，这主要得益于框架中采用的**可嵌套Block**的设计方案。

**可嵌套Block**给予了开发者使用配置文件定义网络的灵活性，但代价是配置文件可读性变差。下面用一个简单的例子来说明。

仓库中实现了一个名为PlainNet的网络，它可以理解为是最简的、一层一层堆叠起来的网络结构，如下图所示。

![图片](https://github.com/civat/DL-Theory-Practice/assets/20459401/df7ac631-3b7a-4eae-8bec-806980dfebe1)

如果把图中的每一个Block替换成一个标准的卷积，如Conv2d（nn_module/conv/convs/Conv2d），那么该网络对应的就是一个完全依靠卷积堆叠起来的网络（不含激活函数和Norm Layer）。

如果把图中的每一个Block替换成一个含Conv-Norm-Act的Block，如ConvNormAct（nn_module/conv/conv_norm_act/ConvNormAct），那么该网络对应的是一个含Norm Layer和激活函数的卷积网络。例如，通过将ConvNormAct Block的参数设置为：conv=Conv2d, norm=nn.BatchNorm2d, act=ReLU，我们可以得到一个标准的Conv-BatchNorm-ReLU结构的网络。

在上面的例子中，Conv2d也是一个Block，只是它不能再嵌套其它Block，所以我们将之称为Meta-Block，简称为M-Block。而ConvNormAct，它的参数conv允许它接收一个其它Block作为它自身的基础构件，所以它是可嵌套的Block，我们将之称为Nestable-Block，简称为N-Block。


