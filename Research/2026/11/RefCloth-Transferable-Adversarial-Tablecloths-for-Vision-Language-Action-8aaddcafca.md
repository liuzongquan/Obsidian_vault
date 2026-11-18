---
title: "RefCloth: Transferable Adversarial Tablecloths for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22736"
tags: ["RefCloth", "对抗纹理", "VLA攻击"]
---

# RefCloth: Transferable Adversarial Tablecloths for Vision-Language-Action Models

优化单一世界锚定对抗桌布纹理，零样本迁移至未见任务与目标策略，使成功率平均下降62.5与43.75个百分点。

[阅读原文](https://arxiv.org/abs/2611.22736)

## 内容

arXiv:2611.22736v1 Announce Type: new
Abstract: Closed-loop vision-language-action (VLA) policies rely continuously on multi-view cameras, yet existing visual attacks typically hijack sensor streams with 2D patches or alter target object meshes that require retraining when manipulation objects change. We introduce RefCloth, a framework that optimizes one persistent adversarial tablecloth on a frozen source policy and deploys it zero-shot across unseen tasks and target models without modifying task objects or cameras. Throughout manipulation, static third-person and moving wrist views observe this shared world-bound texture under evolving occlusions. To generalize across shifting surface views while bridging the gap between differentiable and native renderers, RefCloth combines bounded texture parameterization with shared surface UV transformations and a same-path clean reference that removes static rendering offsets at initialization. Across four LIBERO suites in native simulation, one frozen texture transfers from OpenVLA-OFT to $\pi\_0$ and $\pi\_{0.5}$, reducing success relative to an unoptimized cloth by 62.50 and 43.75 percentage points on average and far exceeding amplitude- and variation-matched random controls. Dual-view audits and target closed-loop camera interventions show that moving wrist exposure drives over twice the standalone drop of the main view with strong synergy, while ablations confirm the roles of UV diversification and path calibration.
