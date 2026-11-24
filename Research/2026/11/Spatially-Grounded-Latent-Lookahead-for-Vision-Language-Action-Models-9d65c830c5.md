---
title: "Spatially Grounded Latent Lookahead for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28839"
tags: ["SG-LL", "VLA", "潜在前瞻"]
---

# Spatially Grounded Latent Lookahead for Vision-Language-Action Models

提出Spatially Grounded Latent Lookahead，以空间教师蒸馏+当前条件瓶颈预测未来潜在表示，改进VLA操作性能。

[阅读原文](https://arxiv.org/abs/2611.28839)

## 内容

arXiv:2611.28839v1 Announce Type: new
Abstract: Vision-language-action (VLA) models benefit from strong semantic representations that support object recognition and instruction understanding. However, precise manipulation also depends on resolving object locations and workspace relations, and on selecting actions with an estimate of how the scene will evolve. Existing geometry-aware methods make the current scene more explicit, while predictive methods model future observations or representations. Yet future information is often neither grounded in a control-relevant spatial state nor directly used to guide action generation. We introduce Spatially Grounded Latent Lookahead (SG-LL), which uses the grounded present as the reference for predicting an actionable near-future representation. A frozen spatial teacher first distills geometric priors into policy-connected spatial tokens. A current-conditioned bottleneck then learns a compact latent that captures future information relative to the present scene. This latent is predicted from the current policy context and initial Action Expert features, without access to future observations or the spatial teacher. Finally, zero-initialized residual fusion incorporates the predicted latent into the Action Expert to refine action generation. Experiments on LIBERO-Plus, CALVIN, and three real-world manipulation tasks demonstrate improvements over
in both simulation and real-robot settings.
