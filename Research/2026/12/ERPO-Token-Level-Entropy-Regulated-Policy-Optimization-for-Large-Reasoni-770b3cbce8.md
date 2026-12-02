---
title: "ERPO: Token-Level Entropy-Regulated Policy Optimization for Large Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.28204"
tags: ["ERPO", "熵正则", "GRPO"]
---

# ERPO: Token-Level Entropy-Regulated Policy Optimization for Large Reasoning Models

ERPO用有界熵门控做token级信用分配，在Qwen2.5多尺度数学推理上优于匹配GRPO。

[阅读原文](https://arxiv.org/abs/2603.28204)

## 内容

arXiv:2603.28204v3 Announce Type: replace-cross
Abstract: Reinforcement learning from verifiable rewards has substantially improved the reasoning capabilities of large language models. Group Relative Policy Optimization (GRPO), however, broadcasts one sequence-level advantage to every token in a response and therefore cannot distinguish token positions with different uncertainty and learning dynamics. We empirically observe that perturbations targeting localized high-entropy regions are more damaging than perturbations targeting low-entropy regions. Motivated by this observation, we propose \textbf{ERPO} (Entropy-Regulated Policy Optimization), a token-level credit-assignment method that uses a bounded entropy gate to emphasize relatively uncertain tokens, normalizes reference-relative policy changes within relative-position buckets, and anchors the resulting token signal to the sign of the sequence-level advantage. ERPO requires neither a learned process-reward model nor additional supervision and can be implemented on top of the GRPO training pipeline. Experiments on four mathematical reasoning benchmarks across three Qwen2.5 model scales evaluate accuracy, response length, output validity, and component contributions. ERPO yields its clearest gains over matched GRPO at the 3B scale and remains competitive at 1.5B and 7B, while avoiding the late-stage response-length and truncation degradation observed in the matched 3B normalization runs.
