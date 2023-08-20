# DL-Theory-Practice

DL-Theory-Practice会尝试用尽可能统一的框架去实现不同的深度学习算法，目前主要会包括图像分类、GAN、目标检测、语义分割、Image-to-Image等。DL-Theory-Practice最大的特点是允许开发者仅通过配置文件可以实现非常丰富的网络定义，这主要得益于框架中采用的**可嵌套Block**的设计方案。

**可嵌套Block**给予了开发者使用配置文件定义网络的灵活性，但代价是配置文件可读性变差。下面用一个简单的例子来说明。

仓库中实现了一个名为PlainNet的网络，它可以理解为是最简的、一层一层堆叠起来的网络结构。


![图片](https://github.com/civat/DL-Theory-Practice/assets/20459401/41aae1ae-dd46-4242-aa97-a58ddf457fb8)
