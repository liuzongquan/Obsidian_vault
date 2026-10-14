---
title: "Fast Trainable Multilinear Bases for Image Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.00053"
tags: ["等距张量网络", "图像压缩", "可训练基"]
---

# Fast Trainable Multilinear Bases for Image Compression

将DFT/DCT推广为数据集自适应等距多线性基，线稿压缩字节数减少约20%。

[阅读原文](https://arxiv.org/abs/2608.00053)

## 内容

arXiv:2608.00053v4 Announce Type: replace-cross
Abstract: The Discrete Fourier Transform (DFT), the Discrete Cosine Transform (DCT), and their block-wise variants underpin most deployed image and video codecs. Their effectiveness rests on three properties: their runtime is near-linear (up to a polylogarithmic factor) in the image size, they are exactly invertible, and they carry few to no parameters. We generalize these transforms to dataset-adaptive isometric multilinear bases that keep all three properties at the cost of a polylogarithmic number of parameters, by parameterizing each basis as an isometric tensor network, inspired by quantum many-body theory, and training one shared basis per image dataset with Riemannian optimization. Because the family contains the DFT and the DCT-IV (a variant of the DCT) as exact points, training can start from these transforms, and it improves on its starting point at the compression level it is trained for. We evaluate the bases on natural photographs and line drawings. On photographs, which the cosine basis already fits well, the best trained basis leads the DCT only under aggressive truncation. On Quick Draw line drawings, under a common codec at matched quality, the best trained basis stores each image in about 20% fewer bytes than the 8x8 block cosine transform of the Joint Photographic Experts Group (JPEG) format, not counting the one-off storage of the basis.
