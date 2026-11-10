---
title: "LAFP: Preserving Latent Action Structure in Latent Policy Learning via Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.10517"
tags: ["LAFP", "潜在动作", "流匹配"]
---

# LAFP: Preserving Latent Action Structure in Latent Policy Learning via Flow Matching

提出LAFP，用流匹配与推理时插值保持潜在动作结构，提升模仿学习成功率。

[阅读原文](https://arxiv.org/abs/2606.10517)

## 内容

arXiv:2606.10517v2 Announce Type: replace
Abstract: Learning high quality latent actions from large-scale unlabeled videos, coupled with limited real-world interaction data for training an action decoder, has emerged as a promising paradigm for scalable latent policy learning. However, existing approaches typically rely on behavior cloning, which tends to collapse inherently multimodal action distributions into unimodal ones, thereby degrading the pretrained latent action structure. While flow matching provides a potential alternative, directly applying it leads to a misalignment between latent actions and physical actions during action decoder training, due to the stochastic nature of the learned policy. To address these, we propose Latent Action Flow Policy (LAFP), which leverages flow matching for latent policy learning and introduces an inference-time interpolation mechanism to mitigate stochasticity-induced misalignment. Experimental results demonstrate that LAFP consistently outperforms prior methods on most downstream imitation learning tasks, achieving an 8.2\% improvement in average success rate while incurring less than 1x additional inference overhead.
