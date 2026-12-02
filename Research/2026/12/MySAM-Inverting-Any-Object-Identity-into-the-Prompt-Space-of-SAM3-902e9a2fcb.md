---
title: "MySAM: Inverting Any Object Identity into the Prompt Space of SAM3"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01964"
tags: ["MySAM", "SAM3", "个性化分割"]
---

# MySAM: Inverting Any Object Identity into the Prompt Space of SAM3

提出MySAM，将参考物体掩码反演为冻结SAM3的提示嵌入，实现个性化同身份分割。

[阅读原文](https://arxiv.org/abs/2612.01964)

## 内容

arXiv:2612.01964v1 Announce Type: new
Abstract: We address personalized segmentation, where given a single reference image with a masked object, the goal is to segment all objects sharing its identity in a new image, and nothing when it is absent. SAM3, the most capable segmentation foundation model, does not support this task since language cannot always describe what sets an object apart from its look-alikes. We show that the prompt space of SAM3, though trained with semantic supervision, can encode object identity. We introduce MySAM, which inverts the masked reference into prompt embeddings of a frozen SAM3, without additional pre-training on labeled object identities; optimization runs once per reference object, and each test image needs one forward pass. Augmented views of the reference alone are not enough to learn the discrimination of the object from its look-alikes. The key is hard but diverse negatives, retrieved from unlabeled images, which steer MySAM from the object's semantics to its identity. MySAM sets a new state of the art on the largest personalized segmentation benchmark to date, the first to include hard negatives, i.e. images with look-alikes present and the object absent.
