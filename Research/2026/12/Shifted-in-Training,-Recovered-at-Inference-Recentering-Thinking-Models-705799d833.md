---
title: "Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04920"
tags: ["OPSD", "recentering", "推理校正"]
---

# Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation

发现思维模型经OPSD后存在激活偏移，提出推理时recentering免训练校正，恢复精度并减少幻觉。

[阅读原文](https://arxiv.org/abs/2612.04920)

## 内容

arXiv:2612.04920v1 Announce Type: new
Abstract: On-policy self-distillation (OPSD) has recently emerged as a popular post-training method for large language models (LLMs). However, when applied directly to thinking models with long chain-of-thought reasoning, it exhibits several critical issues, particularly performance degradation, reference hallucination, and suppressed reconsideration. We identify an activation offset in the OPSD-trained student whose removal mitigates these issues, and show how to measure it: when the student and its original base model are run on a small set of shared prefixes, each consisting of a held-out question followed by a pre-written answer, their averaged residual streams over a fixed token span differ mainly by one common offset vector per layer that is independent of the question. We propose recentering, a simple training-free correction that subtracts this offset at inference, which effectively reverses the performance degradation and curbs reference hallucination and suppressed reconsideration. In experiments on Qwen3 (1.7B, 4B, 8B) and OLMo 3 (7B), recentering recovered the accuracy lost at the full generation budget and retained 58% to 95% of OPSD's accuracy gain at a short budget. Also, on the Qwen3 models, it reduced reference hallucination by 56% to 75% and restored 35% to 63% of the suppressed reconsideration.
