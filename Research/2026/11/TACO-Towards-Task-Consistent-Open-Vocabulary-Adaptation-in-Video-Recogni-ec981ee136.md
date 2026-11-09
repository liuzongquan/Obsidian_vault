---
title: "TACO: Towards Task-Consistent Open-Vocabulary Adaptation in Video Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.25478"
tags: ["TACO", "开放词汇视频", "相对结构蒸馏"]
---

# TACO: Towards Task-Consistent Open-Vocabulary Adaptation in Video Recognition

提出TACO框架，用相对结构蒸馏与专门化投影缓解微调与评测目标不一致，开放词汇视频识别达SOTA。

[阅读原文](https://arxiv.org/abs/2606.25478)

## 内容

arXiv:2606.25478v3 Announce Type: replace
Abstract: Adapting CLIP for open-vocabulary video recognition necessitates a delicate balance between newly acquired video knowledge and the pretrained generalization. While existing studies pursue this generalization-specialization trade-off with additional regularizations or constraints, we argue that they overlook the deviation of representations beyond the fine-tuning data distribution, resulting in suboptimal adaptation effects. We believe such deviation is inherited from the inconsistency between the fine-tuning and evaluation objectives, where model optimization is restricted to the known training distribution but evaluated on unseen ones. In this paper, we introduce \emph{TACO}, a simple yet effective framework to mitigate the potential negative effects induced by this inconsistency. Our key insight is that adaptation should preserve OOD-relevant alignment beyond the training distribution. To this end, we propose \emph{Relative Structure Distillation}, which regularizes the relative geometry of the representation space and suppresses harmful alignment shift during training. We further decouple the representation space from the optimization space with a lightweight specialization projection, allowing task-specific adaptation without directly overspecializing the representations used at test time. \emph{TACO} establishes state-of-the-art performance on diverse benchmarks under cross-dataset and base-to-novel settings. Code will be released at https://github.com/ZMHH-H/TACO.
