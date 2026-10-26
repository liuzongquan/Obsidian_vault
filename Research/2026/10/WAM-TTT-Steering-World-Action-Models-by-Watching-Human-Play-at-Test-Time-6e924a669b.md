---
title: "WAM-TTT: Steering World-Action Models by Watching Human Play at Test Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.06988"
tags: ["WAM-TTT", "测试时训练", "世界动作模型"]
---

# WAM-TTT: Steering World-Action Models by Watching Human Play at Test Time

提出WAM-TTT，仅用无标注人类视频在测试时以自监督更新记忆来引导冻结的世界动作模型。

[阅读原文](https://arxiv.org/abs/2607.06988)

## 内容

arXiv:2607.06988v3 Announce Type: replace-cross
Abstract: Steering robot foundation models (RFMs) toward new task variants or user-preferred behaviors remains challenging, often requiring additional robot demonstrations, task-specific fine-tuning, or long-context conditioning. We present WAM-TTT, a test-time training framework for steering world action models from raw human videos. Rather than treating human videos as trajectories to imitate, WAM-TTT absorbs them into a lightweight adaptive memory inside a frozen WAM through self-supervised video prediction. To make this memory useful for control, we introduce a meta-training stage that aligns human demonstrations with robot behaviors using paired human-robot data and a key--value memory reconstruction objective. At test time, only unlabeled human videos are required to adapt the memory, while the pretrained WAM remains frozen. This enables efficient and reusable steering without robot actions, human-side annotations, or task-specific fine-tuning, while preserving the generalization ability of the foundation model. Extensive experiments show that WAM-TTT consistently outperforms in-context human-video conditioning baselines across diverse manipulation tasks and generalization settings.
