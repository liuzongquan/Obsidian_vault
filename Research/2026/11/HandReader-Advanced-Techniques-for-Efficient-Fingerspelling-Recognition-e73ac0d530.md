---
title: "HandReader: Advanced Techniques for Efficient Fingerspelling Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.10267"
tags: ["HandReader", "手指拼写识别", "RGB关键点融合"]
---

# HandReader: Advanced Techniques for Efficient Fingerspelling Recognition

HandReader用时序平移自适应模块与关键点编码器及双模态联合编码做手指拼写识别，多数据集达SOTA。

[阅读原文](https://arxiv.org/abs/2505.10267)

## 内容

arXiv:2505.10267v2 Announce Type: replace
Abstract: Fingerspelling is a significant component of Sign Language (SL), allowing the interpretation of proper names, characterized by fast hand movements during signing. Although previous works on fingerspelling recognition have focused on processing the temporal dimension of videos, there remains room for improving the accuracy of these approaches. This paper introduces HandReader, a group of three architectures designed to address the fingerspelling recognition task. HandReader$\_{RGB}$ employs the novel Temporal Shift-Adaptive Module (TSAM) to process RGB features from videos of varying lengths while preserving important sequential information. HandReader$\_{KP}$ is built on the proposed Temporal Pose Encoder (TPE) operated on keypoints as tensors. Such keypoints composition in a batch allows the encoder to pass them through 2D and 3D convolution layers, utilizing temporal and spatial information and accumulating keypoints coordinates. We also introduce HandReader\_RGB+KP - architecture with a joint encoder to benefit from RGB and keypoint modalities. Each HandReader model possesses distinct advantages and achieves state-of-the-art results on the ChicagoFSWild and ChicagoFSWild+ datasets. Moreover, the models demonstrate high performance on the first open dataset for Russian fingerspelling, Znaki, presented in this paper. The Znaki dataset and HandReader pre-trained models are publicly available.
