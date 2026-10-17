---
title: "Task-Level Natural Language Priors as Learning Signals for Low-Resource LLM Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.02244"
tags: ["PGT", "任务级先验", "少样本微调"]
---

# Task-Level Natural Language Priors as Learning Signals for Low-Resource LLM Training

提出用正负先验条件损失注入任务级自然语言先验，误导性诊断建议下准确率提升8.2个百分点。

[阅读原文](https://arxiv.org/abs/2609.02244)

## 内容

arXiv:2609.02244v2 Announce Type: replace
Abstract: Large language models (LLMs) often struggle when low-resource training data are ambiguous or incomplete. Task-level natural-language priors can provide useful guidance in such settings, but existing approaches usually treat these priors as input context rather than as learning signals during training. We study how task-level natural-language priors can supply guidance missing from these data through Prior-Guided Tuning (PGT). Its implementation, Contrastive Prior Steering (CPS), retains the supervised objective and adds positive- and negative-prior-conditioned losses with opposing optimization directions. Across AmbiMath, Diagnostic Anchoring, and Jigsaw, CPS achieves near-perfect exact-match accuracy on the synthetic task, improves accuracy under misleading diagnostic suggestions by 8.2 percentage points, and improves average subgroup Macro F1 on Jigsaw by 10.7 percentage points over plain fine-tuning, averaged over the two evaluated models. On Jigsaw, with one tenth of the experimental training data, CPS slightly exceeds full-data plain fine-tuning. These results show how reusable task-level language can complement limited labeled examples without requiring instance-level rationales or preference pairs.
