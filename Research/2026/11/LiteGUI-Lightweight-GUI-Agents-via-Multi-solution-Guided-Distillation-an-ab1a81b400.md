---
title: "LiteGUI: Lightweight GUI Agents via Multi-solution Guided Distillation and Offline Dual-level Policy Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07505"
tags: ["LiteGUI", "GUI Agent", "多解蒸馏"]
---

# LiteGUI: Lightweight GUI Agents via Multi-solution Guided Distillation and Offline Dual-level Policy Optimization

提出LiteGUI轻量纯视觉GUI智能体后训练框架，用多解引导蒸馏与双层GRPO，2B模型OSWorld成功率6.04%升至13.24%。

[阅读原文](https://arxiv.org/abs/2605.07505)

## 内容

arXiv:2605.07505v3 Announce Type: replace
Abstract: We present LiteGUI, a post-training framework for building lightweight vision-only GUI agents. Visual GUI interaction is challenging for compact models because desktop interfaces expose multiple equivalent action affordances (e.g., context menus, toolbar icons, and keyboard shortcuts) and single-reference imitation quickly collapses into repetitive action loops once execution deviates from a fixed template. LiteGUI addresses these challenges through two-stage optimization over logged GUI states without requiring costly online environment rollouts during training. First, we propose Guided Multi-Solution On-Policy Distillation (Guided-OPD), where the student samples completions from its current policy at logged visual states and receives privileged teacher guidance conditioned on the human-verified valid action most matched to the student's sampled behavior. Second, we develop Multi-Solution Dual-Level GRPO (MD-GRPO), which combines set-valued visual action matching with history-conditioned subtask-plan quality supervision to ground step-by-step progress in screenshot evidence. We further develop a scalable data generation pipeline and a corresponding multi-solution dataset, Lite-Dataset, to support the training and evaluation of GUI agents, addressing a gap in the existing literature. Deployed in live closed-loop GUI environments with zero inference-time judge overhead, LiteGUI-2B more than doubles OSWorld task success over its backbone (from 6.04% to 13.24%), while LiteGUI-30B-A3B (3B active parameters) achieves 58.95% on ScreenSpot-Pro, 22.7% on OSWorld, and 88.75% on Lite-Bench.
