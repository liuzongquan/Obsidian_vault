---
title: "Selective Disk Bispectrum: A Complete and Rotation Invariant Image Descriptor"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.19706"
tags: ["SDB", "旋转不变描述子", "图像重建"]
---

# Selective Disk Bispectrum: A Complete and Rotation Invariant Image Descriptor

提出选择性圆盘双谱SDB，系数随基函数线性增长，证明完备性并给出反演算法；在MNIST等分类与多参考对齐中验证。

[阅读原文](https://arxiv.org/abs/2511.19706)

## 内容

arXiv:2511.19706v3 Announce Type: replace-cross
Abstract: The classical bispectrum is a signal representation with two fundamental properties desirable for machine learning. First, it is invariant to translation of the signal, and second the signal can be reconstructed (inverted) from its bispectrum coefficients, up to a translation. These properties, along with its ability to capture higher-order frequency correlations, have made the bispectrum a fixture for signal processing across science and engineering. For image processing, the relevant symmetry is rotation, and the disk bispectrum has been proposed for this domain. However, its size and computation time grow almost cubically with the number of basis functions, making its tractability difficult on downstream tasks. Furthermore, no inversion or completeness proof had previously been proposed. We introduce the Selective Disk Bispectrum (SDB), a structured subset of disk bispectrum coefficients whose size grows linearly with the number of basis functions. We derive an explicit inversion algorithm proving that the SDB is complete, since an image can be reconstructed, up to a rotation, from its SDB coefficients alone. We verify the inversion numerically and demonstrate the SDB's practical benefits for (i) classification and (ii) multi-reference alignment on translated and noisy MNIST, FashionMNIST, and cell microscopy images. (i)~Classification: Across datasets, the SDB fed to an MLP classifier matches learned baselines. (ii)~Rotational MRA: Across datasets, the SDB inversion recovers an image from $N$ noisy rotated copies. Our results bring to images what the classical bispectrum has long provided for 1D signals: an invariant that is complete, efficient, and invertible, and has proven advantages across downstream tasks.
