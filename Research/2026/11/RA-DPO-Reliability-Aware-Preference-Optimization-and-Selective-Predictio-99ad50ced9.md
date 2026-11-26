---
title: "RA-DPO: Reliability-Aware Preference Optimization and Selective Prediction for Sexism Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.12330"
tags: ["RA-DPO", "性别歧视检测", "选择性预测"]
---

# RA-DPO: Reliability-Aware Preference Optimization and Selective Prediction for Sexism Detection

提出RA-DPO，融合标注者一致性与token不确定性构建可靠性分数，用于偏好对筛选与选择性预测，gpt-4o上50%覆盖率准确率达96.2%。

[阅读原文](https://arxiv.org/abs/2608.12330)

## 内容

arXiv:2608.12330v2 Announce Type: replace
Abstract: Sexism detection is subjective, yet most systems reduce multi-annotator labels to a single majority label, discarding annotator agreement and model uncertainty. We propose RA-DPO (Reliability-Aware Direct Preference Optimization), a framework built on standard DPO that combines annotator agreement, model confidence and token-level uncertainty into one reliability score: agreement and token-level uncertainty select training pairs, agreement up-weights them, and the full score decides when the model should abstain. We evaluate on EXIST 2023 and EDOS, fine-tuning gpt-4o and two open-weight 3B models. The score matters most at inference: on gpt-4o, selective prediction lifts RA-DPO to 96.2% accuracy at 50% coverage with true agreement and 88.7% with agreement predicted from text, against 87.9% for its confidence alone, and abstention improves every variant on both corpora. On the open-weight models, however, confidence alone ranks RA-DPO and Standard DPO better than the full score. On the training side, fewer pairs suffice (30% matches full-data DPO on gpt-4o), but size-matched random subsets (50% on gpt-4o, 30% on the 3B models) do as well as reliability-ranked ones.
