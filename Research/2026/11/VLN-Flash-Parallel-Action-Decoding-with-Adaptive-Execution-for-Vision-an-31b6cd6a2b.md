---
title: "VLN-Flash: Parallel Action Decoding with Adaptive Execution for Vision-and-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19287"
tags: ["VLN-Flash", "并行动作解码", "视觉语言导航"]
---

# VLN-Flash: Parallel Action Decoding with Adaptive Execution for Vision-and-Language Navigation

免训练解码器一次前向评估整棵动作前缀树，动作解码提速近3倍，R2R-CE与RxR-CE成功率最高提升2.7点。

[阅读原文](https://arxiv.org/abs/2611.19287)

## 内容

arXiv:2611.19287v1 Announce Type: cross
Abstract: When a vision-and-language navigation policy generates an action sequence autoregressively, the robot waits for a chain of dependent predictions. A small discrete action vocabulary makes it possible to score all short-horizon plans in parallel. We introduce VLN-Flash, a training-free decoder that evaluates the complete action-prefix tree in a single forward pass. Branch-specific attention and matched token positions preserve the original policy's conditional action distribution for each prefix in exact arithmetic. We use the score margin between the stepwise-greedy prefix and its strongest alternative at each depth to decide how many actions to execute. The robot then executes the plan with the highest joint score at the chosen depth before observing again. On matched inputs, VLN-Flash achieves a nearly $3\times$ speedup in action decoding over native autoregression on Uni-NaVid and StreamVLN. Compared with the native autoregressive decoders, it improves success rate and success weighted by path length (SPL) on R2R-CE and RxR-CE, with success gains up to 2.7 percentage points. On a Unitree GO2, VLN-Flash improves navigation success and cuts the mean wait between actions by about 160 ms after subtracting network transmission time.
