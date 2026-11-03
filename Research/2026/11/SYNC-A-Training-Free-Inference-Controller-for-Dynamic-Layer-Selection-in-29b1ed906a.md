---
title: "SYNC: A Training-Free Inference Controller for Dynamic Layer Selection in Multi-Persona Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02636"
tags: ["SYNC", "多人物对齐", "steering向量"]
---

# SYNC: A Training-Free Inference Controller for Dynamic Layer Selection in Multi-Persona Alignment

SYNC免训练地为每个人格动态选择注入层，在28个人格配置中21个领先。

[阅读原文](https://arxiv.org/abs/2611.02636)

## 内容

arXiv:2611.02636v1 Announce Type: cross
Abstract: Steering vectors align a model at inference time without touching its weights, but eliciting several personas at once is a different problem from eliciting one. Prior multi-persona steering approaches predetermine both how persona vectors are combined and the specific layers at which they are injected. Moreover, this static commitment introduces substantial offline search costs to identify suitable target layers, despite the fact that optimal intervention strengths vary dynamically across both decoding steps and distinct personas. We introduce SYNC (SensitivitY-guided iNference Control), a novel training-free inference control framework compatible with pre-existing steering vectors. SYNC dynamically estimates each layer's sensitivity to every persona via cosine similarity trajectories, assigning each persona to its optimal injection layer at every decoding step. Across two models, two persona profiles and steering vectors from both unsupervised and supervised extraction, SYNC leads on 21 of 28 persona configurations, significantly on 15. Code is available at \href{https://github.com/yosefnuragaw/sync}{this https URL}.
