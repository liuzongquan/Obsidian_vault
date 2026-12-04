---
title: "Similarity-covariant SimGaussDerResNets for joint generalization over scales and image orientations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05922"
tags: ["SimGaussDerResNets", "尺度协变", "高斯导数网络"]
---

# Similarity-covariant SimGaussDerResNets for joint generalization over scales and image orientations

提出可证明相似性协变的高斯导数残差网络，用共享权重多尺度方向通道与池化实现尺度与朝向泛化，并在新构建的密集朝向Fashion-MNIST变体上验证。

[阅读原文](https://arxiv.org/abs/2612.05922)

## 内容

arXiv:2612.05922v1 Announce Type: new
Abstract: Regular non-covariant deep networks often fail to recognise objects at scales and for orientations that are not spanned by the training data. Here, we introduce provably similarity-covariant Gaussian derivative residual networks (SimGaussDerResNets) and show that they allow for generalization to previously unseen scales and image orientations. The network architecture combines scale-normalised and steerable Gaussian derivative layers across multiple scale and orientation channels with shared weights, with combined orientation pooling and scale pooling over the channels to obtain provably invariant responses with respect to the tasks of image classification or object detection. According to the continuous formulation, the architecture is provably both covariant and invariant under (direct) similarity transformations, whereas the proposed discrete implementation provides approximations in these respects.
To improve the computational efficiency of deep networks based on Gaussian derivative layers, we here introduce spatial subsampling stages between the residual blocks, in a manner inspired by the notion of hybrid pyramids. By experiments on the existing rescaled Fashion-MNIST, CIFAR-10 and STL-10 datasets, we demonstrate that this has only minor influence on the scale generalization properties.
The composed network is then evaluated on a newly introduced variant of the Fashion-MNIST dataset, with copies of its test set created to systematically cover objects of different sizes and orientations that have not been seen during training, and with a much denser sampling of the image orientations than considered in previous similarity-covariant networks. On this benchmark, the SimGaussDerResNets achieve good accuracy, as well as quite strong scale and orientation generalization and selection properties.
