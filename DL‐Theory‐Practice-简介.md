DL-Theory-Practice会尝试用尽可能统一的框架去实现不同的深度学习算法，目前主要会包括图像分类、GAN、目标检测、语义分割、Image-to-Image等。DL-Theory-Practice最大的特点是允许开发者仅通过配置文件可以实现非常丰富的网络定义，这主要得益于框架中采用的**可嵌套Block**的设计方案。

**可嵌套Block**给予了开发者使用配置文件定义网络的灵活性，但代价是配置文件的可读性变差。与**可嵌套Block**设计相关的核心概念有三个：

1. **Network**：定义网络主体结构；
2. **Meta-Block**：简写为M-Block，定义原子化的网络基础构件（Building Block）。M-Block无法嵌套其它Block；
3. **Nestable-Block**：简写为N-Block，定义可嵌套的网络基础构件（Building Block）。N-Block中可以嵌套任意的N-Block或M-Block。

下面对这几个概念进行更详细说明。在实际使用中，下面内容中涉及到的所有设置项都可以在配置文件中实现，无需修改任何代码（配置文件单独介绍）。

# Network

Network用来定义网络的主体结构。例如，仓库中实现了一个名为PlainNet的网络，它可以理解为是最简的、一层一层堆叠起来的网络，如下图所示。

![图片](https://github.com/civat/DL-Theory-Practice/assets/20459401/df7ac631-3b7a-4eae-8bec-806980dfebe1)

一般来说，Network由一系列的Block构成，我们可以通过设置不同的Block来实现不同的模型。

例如：
1. 如果把图中的每一个Block替换成一个标准的卷积，如Conv2d（nn_module/conv/convs/Conv2d），那么该网络对应的就是一个完全依靠卷积堆叠起来的网络（不含激活函数和Norm Layer）。

2. 如果把图中的每一个Block替换成一个含Conv-Norm-Act的Block，如ConvNormAct（nn_module/conv/conv_norm_act/ConvNormAct），那么该网络对应的是一个含Norm Layer和激活函数的卷积网络。例如，通过将ConvNormAct Block的参数设置为：conv=Conv2d, norm=nn.BatchNorm2d, act=ReLU，我们可以得到一个标准的Conv-BatchNorm-ReLU结构的网络。

除了上面的例子，Network中的Block可以设置为任意仓库中实现的Block（nn_module/conv目录下的类）。

在上面的例子中，Conv2d也是一个Block，只是它不能再嵌套其它Block，所以我们将之称为Meta-Block，简称为M-Block。而ConvNormAct，它的参数conv允许它接收一个其它Block作为它自身的基础构件，所以它是可嵌套的Block，我们将之称为Nestable-Block，简称为N-Block。

# Meta-Block

Meta-Block简称为M-Block，它是指无法嵌套其它Block的Block。例如，在上面的例子中，Conv2d是一个M-Block，因为它无法再嵌套其它Block。

目前仓库中实现的M-Block只有两个：
1. Conv2d：标准的2d卷积
2. Conv2dTranspose：标准的2d转置卷积

# Nestable-Block

Nestable-Block简称为N-Block，它是指可以嵌套其它Block的Block。例如，在上面的例子中，ConvNormAct是一个N-Block，因为我们可以通过设置它的“conv”参数来将其Block设置为任意仓库中实现的Block。

除了常规与卷积操作相关的参数，N-Block通常包含一个或多个conv参数，如下所示（以ConvNormAct为例）：

`def __init__(self, in_channels, out_channels, stride, norm=nn.BatchNorm2d, act=nn.ReLU, dropout=0.0, pre_act=False, conv=Conv2d):`

可以将conv设置为任意其它Block来实现特定模型的设计。
