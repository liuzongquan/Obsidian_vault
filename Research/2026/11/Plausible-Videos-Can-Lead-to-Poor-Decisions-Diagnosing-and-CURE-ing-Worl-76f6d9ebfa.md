---
title: "Plausible Videos Can Lead to Poor Decisions: Diagnosing and CURE-ing World Models for Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22561"
tags: ["CURE", "世界模型", "规划可信度"]
---

# Plausible Videos Can Lead to Poor Decisions: Diagnosing and CURE-ing World Models for Planning

指出视觉逼真的世界模型可能给出糟糕规划，提出证书引导的CURE方法，在多个域降低后悔值10-64%。

[阅读原文](https://arxiv.org/abs/2611.22561)

## 内容

arXiv:2611.22561v1 Announce Type: new
Abstract: Action-conditioned world models are increasingly used as world models for planning, yet a world model that makes plausible, realistic-looking videos that are consistent with the training data can produce poor decisions. We address two key questions: (1) when can we trust a world model for planning, and (2) what should we do when we cannot? We introduce CURE (Certify, Upweight, Rollout, Explore), a certificate-guided technique that assesses whether a world model can be trusted for planning and determines what to do next: whether to upweight the training data to debias the model; roll out more samples at test time; or explore by collecting new data where support (how well the training data cover the planner's decisions) is missing. We deploy CURE across multiple domains, spanning simulated physics based on PhyWorld, MuJoCo arm control, and Language-Table pushing in simulation and on real videos. The decisions our certificate trusts have lower regret than those it does not (e.g., 0.06 vs. 0.38 on Language-Table sim and 0.07 vs. 0.38 on MuJoCo contact), whereas video perceptual quality does not identify good decisions. By focusing on decision quality rather than perceptual quality, CURE lowers regret over the best pessimistic decision rule by 10-25% across support levels, and over world-action models, search and policy learning by 41-64%, given the same data.
