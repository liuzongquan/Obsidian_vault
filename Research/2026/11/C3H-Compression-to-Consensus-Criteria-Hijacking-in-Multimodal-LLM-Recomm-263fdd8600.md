---
title: "C3H: Compression-to-Consensus Criteria Hijacking in Multimodal LLM Recommender Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32780"
tags: ["C3H", "多模态推荐攻击", "压缩共识偏差"]
---

# C3H: Compression-to-Consensus Criteria Hijacking in Multimodal LLM Recommender Systems

论文揭示多模态LLM推荐系统的压缩到共识偏差，提出推理期攻击C3H提升目标条目曝光度。

[阅读原文](https://arxiv.org/abs/2611.32780)

## 内容

arXiv:2611.32780v2 Announce Type: replace-cross
Abstract: Multimodal large language models (MLLMs) are transforming recommender systems into content-aware decision systems. In these systems, multimodal compression and cross-modal fusion are often viewed as robustness-enhancing mechanisms against content manipulation, as compression can filter noisy signals and cross-modal consensus can suppress inconsistent anomalies. We challenge this assumption by showing that the same process can expose a compression-to-consensus (C2C) bias in ranking decisions. Signals that remain salient after compression and receive consistent support across modalities can gain disproportionate influence in candidate comparison, offering an exploitable direction for content manipulation. In this paper, we introduce C3H, a novel inference-time attack that exploits this vulnerability. Rather than relying on noisy perturbations or training-time poisoning, C3H promotes a target item by tailoring its multimodal content to align with the decision criteria implicitly expressed by the recommender. Extensive experiments demonstrate that C3H substantially increases target-item exposure while maintaining overall recommendation utility. Code is available at https://github.com/GuoweiGuan666/C3H.
