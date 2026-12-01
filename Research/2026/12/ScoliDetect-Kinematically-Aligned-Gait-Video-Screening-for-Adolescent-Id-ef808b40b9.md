---
title: "ScoliDetect: Kinematically Aligned Gait-Video Screening for Adolescent Idiopathic Scoliosis with a Structured Clinical Prior"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.20969"
tags: ["ScoliDetect", "脊柱侧弯", "步态视频"]
---

# ScoliDetect: Kinematically Aligned Gait-Video Screening for Adolescent Idiopathic Scoliosis with a Structured Clinical Prior

提出可解释步态视频筛查框架ScoliDetect，用运动学知识图和多模态融合筛查青少年特发性脊柱侧弯，外部ROC-AUC达0.972。

[阅读原文](https://arxiv.org/abs/2608.20969)

## 内容

arXiv:2608.20969v2 Announce Type: replace
Abstract: Multimodal clinical AI is limited by weakly aligned inputs and the absence of domain-specific interpretable representations, particularly when learning from dense video stream, structured time-series, and template-based kinematic text. Here we present ScoliDetect, an explainable framework for adolescent idiopathic scoliosis screening from monocular gait video, built around a kinematic knowledge map (KKM) and complementary template-based kinematic text derived from per-sequence pose statics. KKM is a fixed-index structured representation that encodes gait features across absolute motion, self-skeleton configuration and joint-joint signal correlation, providing anchor-referenced multimodal fusion and factor-level interpretation. We integrate video, KKM, and template-based kinematic text through bidirectional cross-attention with latent-bottleneck aggregation. In a multicenter cohort (n = 1,858 after exclusions), prespecified supervised ablations on an external screening cohort show that KKM-mediated multimodal fusion outperforms unimodal models and late concatenation. Under a staged training protocol, trimodal contrastive pretraining is applied after architecture selection as representation initialization, improving external ROC-AUC from 0.961 to 0.972. Furthermore, the structured nature of the KKM provides inherent, factor-level attributions mapped directly to specific kinematic phases and skeletal indices, offering verifiable interpretability. The results demonstrate that embedding explicit structural topologies into latent spaces significantly enhances both the generalization and explainability of multimodal pattern analysis systems.
