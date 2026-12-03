---
title: "How Far Should Unlearning Go? Reference-Calibrated LLM Unlearning with Retain-Only Proxies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03711"
tags: ["LLM遗忘", "参考校准", "LoRA"]
---

# How Far Should Unlearning Go? Reference-Calibrated LLM Unlearning with Retain-Only Proxies

提出参考校准遗忘框架，用retain-only代理模型控制LLM遗忘训练的过冲。

[阅读原文](https://arxiv.org/abs/2612.03711)

## 内容

arXiv:2612.03711v1 Announce Type: cross
Abstract: Large language model unlearning aims to remove the influence of specific training data while preserving model utility, yet continued optimization can drive target preferences below the retain-only model's level, causing distributional overshoot. We propose Reference-Calibrated Unlearning, decoupling target-behavior estimation from training regulation. Specifically, LoRA Reference Construction (LRC) fine-tunes the base model on the retain set via LoRA to build a low-cost retain-only proxy reference model; Reference-Guided Early Stopping (RGES) selects checkpoints and stops training based on behavioral gaps between unlearning checkpoints and the reference model, while Reference-Guided Distillation (RGD) supervises updates directly with the reference model's output distributions. Preliminary experiments on TOFU and MUSE support our framework for reference construction and unlearning calibration.
