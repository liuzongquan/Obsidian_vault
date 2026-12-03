---
title: "Auditing Safety Preference Supervision with Recorded Derivations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27266"
tags: ["偏好标注", "符号化标注", "安全对齐"]
---

# Auditing Safety Preference Supervision with Recorded Derivations

提出符号化偏好标注，使每条偏好标签可由记录的属性判定与规则重算，并训练DPO策略检验拒答表现。

[阅读原文](https://arxiv.org/abs/2610.27266)

## 内容

arXiv:2610.27266v2 Announce Type: replace-cross
Abstract: Preference labels align model training, but the judgments behind them are difficult to inspect or verify. In this paper, we examine how preference construction can be checked when intermediate decisions are recorded, and which of them remain uncertain. We present Symbolic Preference Labeling, a method in which a pretrained language model classifies predefined attributes of prompts and responses. Explicit rules assign response verdicts, and a fixed verdict ranking determines the preference label. Each preference label has a recorded derivation: the response verdicts and preference label can be recomputed from the stored attribute assignments, rules, and verdict ranking without rerunning the language model. On 200 prompts annotated by human raters, the language model produces valid structured outputs for 192 prompts. All eight parsing failures occur in the subset of self-harm prompts marked as harmful. Using 465 preference pairs, we train one policy model with direct preference optimization across five training seeds. Mean measured benign refusal is 40.82 percent on 1,319 benign prompts that resemble unsafe ones, and mean measured toxic refusal is 84.98 percent on 655 toxic prompts. This study distinguishes the reproducibility of preference labels from attribute correctness. The recorded derivations make preference construction open to inspection, while attribute correctness and semantic safety require separate validation.
