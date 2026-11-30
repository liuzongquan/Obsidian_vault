---
title: "V-FIND: Revealing the Intrinsic Forgery Knowledge Encoded in Video Forgery Detectors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03008"
tags: ["V-FIND", "视频伪造检测", "神经元"]
---

# V-FIND: Revealing the Intrinsic Forgery Knowledge Encoded in Video Forgery Detectors

提出V-FIND定位视频伪造检测器中的稀疏取证神经元，仅训练线性分类器即跨基准有效。

[阅读原文](https://arxiv.org/abs/2608.03008)

## 内容

arXiv:2608.03008v2 Announce Type: replace-cross
Abstract: As generated videos become increasingly realistic, reliable video forgery detection is increasingly important. Existing studies typically optimize and use video forgery detectors as black boxes, while the latent forgery-discriminative knowledge inside them remains largely unexplored. Instead of continuing to rely on resource-intensive full-model retraining to steadily improve detection performance, we ask whether video forgery detection can also be achieved by uncovering and activating sparse forensic knowledge within the detector. We find that a sparse set of functionally specialized neurons encodes more forgery-discriminative knowledge, enabling a compact and effective forensic readout. Based on this insight, we propose a video forgery-intrinsic neuron discovery (V-FIND) framework for video forgery detection. V-FIND first localizes critical layers that exhibit discrepancies between real and forged videos, and then identifies latent anchor neurons that consistently carry forgery-discriminative signals, forming a compact forensic subspace. With the original backbone frozen and only a lightweight linear classifier trained, this subspace still delivers strong detection performance across multiple external benchmarks for generated videos. Further neuron intervention experiments provide direct evidence for the functional specificity of the discovered neurons. Overall, these results suggest that a compact subset encodes more forgery-discriminative knowledge that is extractable and reusable, offering a new perspective on understanding and exploiting the intrinsic forensic capability of video forgery detectors.
