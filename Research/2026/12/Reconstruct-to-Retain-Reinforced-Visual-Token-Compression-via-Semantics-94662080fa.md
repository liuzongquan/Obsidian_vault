---
title: "Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03818"
tags: ["Re2Re", "视觉token压缩", "长视频"]
---

# Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards

Re2Re以被丢弃特征的重建误差为奖励训练token选择器，端到端加速4.32倍且精度不降。

[阅读原文](https://arxiv.org/abs/2612.03818)

## 内容

arXiv:2612.03818v1 Announce Type: new
Abstract: Long-video understanding incurs high inference costs due to visual token redundancy. Visual token compression mitigates these costs by retaining a representative subset of tokens, typically employing attention or similarity as heuristics for importance. Ideally, the retained subset should preserve the visual information contained in the discarded tokens; however, such heuristic scores often fail to align with this objective. Rather than relying on these ad-hoc criteria, a more direct approach is to evaluate information preservation via feature reconstruction, utilizing the reconstruction error as a learning signal to guide token selection. Building on this insight, we introduce Re2Re, which Reconstructs discarded visual features to learn how to Retain optimal visual tokens. We first train a masked feature reconstruction model to predict missing visual features from a visible token subset. Subsequently, we freeze this model to serve as a reward model to train a lightweight selector via reinforcement learning that assigns higher rewards to subsets with lower reconstruction error. At inference, the selector scores all visual tokens in a single forward pass and feeds the selected features directly to the language model. Experiments across diverse model families and video benchmarks show that Re2Re preserves accuracy, even outperforming uncompressed baselines in several settings, while achieving a $4.32\times$ end-to-end speedup with a marginal compression overhead of 87ms. Furthermore, Re2Re generalizes effectively across model sizes within the same family, enabling plug-and-play selector transfer without retraining.
