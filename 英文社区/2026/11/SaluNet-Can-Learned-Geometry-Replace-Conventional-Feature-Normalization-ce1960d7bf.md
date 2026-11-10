---
title: "SaluNet: Can Learned Geometry Replace Conventional Feature Normalization?"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-11-10T01:58:05+08:00"
link: "https://discuss.huggingface.co/t/salunet-can-learned-geometry-replace-conventional-feature-normalization/191606"
tags: ["SaluNet", "归一化", "CIFAR-100"]
---

# SaluNet: Can Learned Geometry Replace Conventional Feature Normalization?

研究提出SaluNet框架，用可学习逐元素变换SALU及SWALU/GALU激活替代常规归一化层，并在CIFAR-100与ImageNet-1K上评测。

[阅读原文](https://discuss.huggingface.co/t/salunet-can-learned-geometry-replace-conventional-feature-normalization/191606)

## 内容

I would like to highlight an interesting research contribution by **Prof. Mourad Zaied**, introducing SaluNet, a framework that explores an alternative perspective on normalization in modern deep learning architectures.

The central idea is particularly interesting: instead of relying on batch-wise or activation statistics, can learnable transformations provide an effective alternative to conventional normalization layers?

The proposed framework introduces three key components:

* **SALU:** A learnable elementwise transformation designed to replace conventional normalization layers.
* **SWALU and GALU:** Learnable activation alternatives inspired by Swish and GELU.
* **SaluNet-C and SaluNet-T:** Extensions of this approach to Convolutional Neural Networks and Vision Transformers.

The reported experiments on CIFAR-100 and ImageNet-1K explore the framework’s performance under different batch-size configurations.

What I find particularly interesting is the broader research direction: rethinking fundamental architectural choices in deep learning rather than simply modifying existing components.

**Resources:**

![:page_facing_up:](https://emoji.discourse-cdn.com/apple/page_facing_up.png?v=16 ":page_facing_up:") Paper: [LinkedIn](https://lnkd.in/e_m2SWb5)

![:laptop:](https://emoji.discourse-cdn.com/apple/laptop.png?v=16 ":laptop:") Code, configurations and pretrained models: [LinkedIn](https://lnkd.in/en7_SSp8)

![:bird:](https://emoji.discourse-cdn.com/apple/bird.png?v=16 ":bird:") Original announcement:

I would be interested in hearing the community’s thoughts:

Could learnable geometric transformations offer a promising direction for reducing the dependence of deep learning architectures on conventional normalization techniques?

#DeepLearning #ComputerVision [![:hugs:](https://emoji.discourse-cdn.com/apple/hugs.png?v=16 ":hugs:")Transformers](https://discuss.huggingface.co/c/transformers/9) #CNN [Research](https://discuss.huggingface.co/c/research/7)

1 post - 3 participants

[Read full topic](https://discuss.huggingface.co/t/salunet-can-learned-geometry-replace-conventional-feature-normalization/191606)
