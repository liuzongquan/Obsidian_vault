---
title: "Alignment by Confident Debate: Preference Learning from Multi-Agent Debate"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09568"
tags: ["AbCD", "多智能体辩论", "偏好学习"]
---

# Alignment by Confident Debate: Preference Learning from Multi-Agent Debate

提出AbCD将多智能体辩论轨迹转为偏好数据，无需金标准答案，后训练最多提升共识准确率21.5个百分点。

[阅读原文](https://arxiv.org/abs/2611.09568)

## 内容

arXiv:2611.09568v1 Announce Type: new
Abstract: Post-training language models for reasoning typically rely on gold answers, task-specific verifiers, or learned reward models, limiting scalability when such signals are scarce. Multi-agent debate offers a self-supervised alternative, but converting debate into reliable training supervision remains challenging: majority voting weights agreeing responses equally, lacks a principled tie-breaking rule, and is ill-defined for open-ended tasks without a canonical answer; likelihood-based scoring can conflate fluency with correctness; and homogeneous committees may reinforce correlated errors. We introduce Alignment by Confident Debate (AbCD), which converts debate traces into preference data without gold answer labels. A sampling-diverse committee debates each problem, after which final answers are clustered by task-level semantic equivalence. We use verifiable tasks (mathematical reasoning, multiple-choice quantitative QA, and executable code-generation) as a controlled test bed: their answer keys or executable checkers let us evaluate the quality of debate-derived supervision against ground truth, even though the oracle itself never uses gold labels. Post-training on the resulting preferences outperforms inference-only ensembling and debate, as well as SFT on the same traces, across five model families spanning 1B to 8B parameters and four datasets, improving consensus accuracy, with a maximum gain of $21.5\_{pp}$. Ablations show that the approach transfers to a larger model and to code generation, while also revealing limitations of heterogeneous committees and agreement-based weighting. Overall, the results suggest that debate traces can yield useful preference supervision when answer equivalence is combined with confidence-weighted disagreement.
