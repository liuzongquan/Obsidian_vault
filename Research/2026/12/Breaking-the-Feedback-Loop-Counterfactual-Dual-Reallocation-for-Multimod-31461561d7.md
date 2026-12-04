---
title: "Breaking the Feedback Loop: Counterfactual Dual Reallocation for Multimodal Imbalanced Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05437"
tags: ["CDR", "多模态不平衡", "反事实重分配"]
---

# Breaking the Feedback Loop: Counterfactual Dual Reallocation for Multimodal Imbalanced Learning

提出反事实双重分配CDR，打断多模态不平衡反馈循环，不增参数提升鲁棒性。

[阅读原文](https://arxiv.org/abs/2612.05437)

## 内容

arXiv:2612.05437v1 Announce Type: new
Abstract: Multimodal imbalanced learning aims to prevent multimodal models from over-relying on a subset of modalities and under-exploiting complementary evidence. Existing methods primarily mitigate modality competition by regulating encoder optimization, overlooking the role of the decision layer in allocating classwise evidence and returning supervision to modality encoders. In this paper, we identify an imbalance-reinforcing feedback loop: unequal modality learning biases classwise decision allocation, which in turn determines the supervision returned to each modality, reinforcing the imbalance. Encoder-side modulation can rebalance encoder optimization, yet it cannot directly intervene in the decision layer that determines the supervision returned to each modality. To interrupt this feedback loop, we propose Counterfactual Dual Reallocation (CDR), a dual-sided optimization framework. On the encoder side, CDR preserves modality-specific supervision through counterfactual residual transport. On the decision side, CDR reallocates classwise decision updates according to counterfactual modality evidence, with detached evidence accumulated over each epoch to provide reliable guidance despite sparse class observations within individual mini-batches. CDR introduces no additional trainable parameters or inference overhead while consistently improving both multimodal performance and robustness across multiple benchmarks, fusion architectures, and controlled settings.
