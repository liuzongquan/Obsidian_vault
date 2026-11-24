---
title: "When Local Semantics Disagree: Learning to Detect Fake News through Weakly Supervised Cross-Modal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28711"
tags: ["DMIL", "虚假新闻检测", "弱监督"]
---

# When Local Semantics Disagree: Learning to Detect Fake News through Weakly Supervised Cross-Modal Reasoning

提出双分支多示例学习框架DMIL，用局部到全局的跨模态不一致建模进行弱监督多模态假新闻检测。

[阅读原文](https://arxiv.org/abs/2611.28711)

## 内容

arXiv:2611.28711v1 Announce Type: new
Abstract: The rapid proliferation of multimodal social media content has made fake news detection a pressing challenge for the vision-language community. Most existing approaches rely on coarse global similarity between text and images, which overlooks subtle, uneven cross-modal inconsistencies -- such as sentiment-scene mismatches, object-level manipulations, or semantic dissonance between visual and textual cues. Moreover, these models treat all inconsistencies as equally informative, ignoring domain-specific variation in how such conflicts manifest, which limits both generalization and interpretability. To address these challenges, we propose DMIL, a dual-branch multiple instance learning framework that formulates multimodal fake news detection as a weakly supervised learning problem. Each news article is treated as a bag of visual and textual instances processed through two complementary branches: an embedding-space branch that aggregates global semantics via expert-guided modality fusion, and an instance-space branch that models cross-modal inconsistencies across local-to-global granularities. A retrieval-augmented, domain-adaptive router further contextualizes inconsistencies using retrieved domain exemplars and dynamically fuses multi-level cues. Extensive experiments on public misinformation benchmarks demonstrate that DMIL achieves competitive state-of-the-art performance and demonstrates strong discriminative capability against fake news across different domains.
