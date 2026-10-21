---
title: "Self-Distillation for Supervised Fine-Tuning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25497"
tags: ["GCD", "自蒸馏", "监督微调"]
---

# Self-Distillation for Supervised Fine-Tuning

提出Gold-Conditioned Distillation，让同一模型以金答案为条件作教师，软化SFT目标并提升新任务准确率。

[阅读原文](https://arxiv.org/abs/2610.25497)

## 内容

arXiv:2610.25497v1 Announce Type: new
Abstract: Supervised fine-tuning treats the expert demonstration or gold response as a one-hot target, suppressing valid alternative continuations that the model would otherwise assign probability to. We propose Gold-Conditioned Distillation (GCD), a method that turns expert demonstrations into model-native supervision. GCD uses one model as both teacher and student: the teacher conditions on a prompt containing the gold response in context, the student conditions on the original prompt as at inference, and the student is trained to minimize the forward KL divergence to the teacher's next-token distribution at each gold response token. This lets the model use its prior knowledge to teach itself the new task: correctness is anchored by the gold response, while the soft target preserves plausible alternatives. Across various training tasks on Qwen and Llama models, GCD improves new-task accuracy over SFT and generally reduces degradation on general benchmarks.
