---
title: "JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05108"
tags: ["VLA剪枝", "patch-token联合", "LIBERO"]
---

# JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models

JPT-Pruner免训练联合剪枝视觉patch与LLM token，token-only配置省51.73% FLOPs而成功率仅降0.02点。

[阅读原文](https://arxiv.org/abs/2612.05108)

## 内容

arXiv:2612.05108v1 Announce Type: new
Abstract: Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large language model (LLM) better preserves task performance but leaves VE computation unchanged. To balance these trade-offs, we propose JPT-Pruner, a training-free framework that jointly prunes patches before the VE and tokens before the LLM using independent retention budgets, without modifying the VLA architecture. Specifically, we use the LLM attention maps from the previous observation to predict the patch and token importance maps of the current observation through inter-observation visual matching. The predicted importance maps guide both patch and token pruning without extra full-token inference passes. On four LIBERO suites with $\pi\_{0.5}$, JPT-Pruner (token-only) saves 51.73% of average per-episode FLOPs with a success rate (SR) drop of only 0.02 percentage points; JPT-Pruner (patch-only) achieves the lowest VE cost; and JPT-Pruner (joint) nearly halves the unpruned model's VE cost with an SR drop of 0.40 percentage points. Latency measurements confirm full-pipeline speedups. Further evaluations on OpenVLA-OFT and a real robotic platform support the applicability of our method across models and in real-world settings. Code will be publicly released.
