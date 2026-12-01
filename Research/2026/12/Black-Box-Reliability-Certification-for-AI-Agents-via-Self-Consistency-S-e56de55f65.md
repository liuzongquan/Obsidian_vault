---
title: "Black-Box Reliability Certification for AI Agents via Self-Consistency Sampling and Conformal Calibration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.21368"
tags: ["可靠性认证", "自一致性", "保形校准"]
---

# Black-Box Reliability Certification for AI Agents via Self-Consistency Sampling and Conformal Calibration

提出黑盒可靠性认证，用自一致性采样与保形校准给出无需访问模型的可靠性水平。

[阅读原文](https://arxiv.org/abs/2602.21368)

## 内容

arXiv:2602.21368v2 Announce Type: replace-cross
Abstract: Given a black-box AI system and a task, how far can a practitioner trust its answers? We answer with a reliability level: a single number per system-task pair that needs only API access. Each query is answered K times, the distinct answers are ranked by frequency, and a labeled calibration set fixes how far down the ranking an acceptable answer lies. Split-conformal calibration of this rank gives a finite-sample, distribution-free guarantee that holds for any system: with probability at least 1 - alpha, the prediction set contains an acceptable answer or flags that the answer may lie outside the sampled candidates. When the threshold exceeds one, the flag is raised on every unanimous item, so the guarantee is then weak for individual items. The reliability level is the conformal estimate of how often the most frequent answer alone is acceptable. Across five benchmarks and five models from three families, it ranges from 66.5% (GPT-4.1-nano on MMLU) to 96.8% (GPT-4.1 on TruthfulQA), with one-sided 95% lower bounds 1.5 to 8.5 points below. At alpha = 0.1, raw coverage on the items a system can solve (a post-hoc diagnostic) is at least 0.949 in all fifteen configurations. We also report two negative findings: a single-call LLM judge approves 38 to 94% of the incorrect answers it sees, and certified early stopping saves no samples at typical API budgets.
