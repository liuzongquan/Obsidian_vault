---
title: "When the Trace Is the Memory: Revising Stale Visual Reasoning Without Forgetting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00772"
tags: ["ReX", "视觉推理修订", "VLM记忆"]
---

# When the Trace Is the Memory: Revising Stale Visual Reasoning Without Forgetting

提出免训练框架ReX，重推导被更新帧相关推理并裁掉受影响token，在8个VLM上提升视觉更新后的成对准确率。

[阅读原文](https://arxiv.org/abs/2612.00772)

## 内容

arXiv:2612.00772v1 Announce Type: new
Abstract: Vision-language models (VLMs) can reason over sequential visual inputs, generating textual reasoning traces that support subsequent decisions. When an earlier frame is updated after other frame images have been removed from context, the reasoning trace becomes the only remaining memory of those images. It creates a fundamental challenge: discarding the trace loses visual information of unchanged frames, while retaining it preserves stale reasoning that can bias subsequent reasoning. To address this challenge, we propose ReX (Re-derive and Excise), a training-free framework for revising stale visual reasoning while preserving relevant visual memory. First, ReX re-derives the reasoning segment associated with the updated frame. It then employs a total-effect likelihood contrast to identify affected tokens in subsequent reasoning and iteratively removes the segments containing them. Experiments on 8 VLMs from 3 model families (4-38B) demonstrate that ReX improves pair accuracy over direct-effect excision by 12.2 and 17.2 percentage points, over trace truncation by 15.9 and 15.5 points, and over re-derivation by 4.4 and 4.5 points, respectively. Together, these results demonstrate that selectively revising stale reasoning can improve adaptation to visual updates while preserving information about unchanged visual evidence.
