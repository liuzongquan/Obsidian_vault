---
title: "Towards Zero-Shot Transfer Across Embodiments For Driving VLAs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02341"
tags: ["驾驶VLA", "跨具身迁移", "BEV-Forcing"]
---

# Towards Zero-Shot Transfer Across Embodiments For Driving VLAs

研究驾驶VLA多数据集训练与BEV-Forcing辅助目标，分析跨具身零样本迁移收益随数据规模变化。

[阅读原文](https://arxiv.org/abs/2609.02341)

## 内容

arXiv:2609.02341v2 Announce Type: replace
Abstract: Vision-Language-Action models (VLAs) have shown strong potential in autonomous driving by leveraging multimodal pretraining for instruction following, visual reasoning, and scene-level generalization. In robotic manipulation, scaling VLA fine-tuning across multiple robot setups--especially when unifying representations across embodiments--has been shown to improve in-dataset performance and cross-embodiment generalization; in autonomous driving, however, VLAs remain largely trained on individual datasets and are rarely evaluated for zero-shot transfer to unseen datasets and camera rigs; furthermore naively adding more datasets to the training data does not necessarily lead to better performance within seen embodiments. To address these problems, we study multi-dataset training for the driving task and BEV-Forcing, an auxiliary objective that transfers ground-plane object-layout information from a specialized Bird's-Eye-View model into the VLA backbone. By encouraging the model to represent object position through a shared BEV spatial interface, we show that an auxiliary task such as BEV-Forcing can improve both in-distribution and out-of-distribution performance when training on a small number of camera rigs. As the number of training embodiments increases, however, the benefits of the auxiliary task are reduced; we present this as evidence that new techniques in the literature may see their benefits diminish when simply scaling up training diversity, which motivates presenting results taking into account data scaling.
