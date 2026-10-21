---
title: "BR-MoE: Budgeted Semantic Release for Privacy-Preserving Traffic Analytics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27026"
tags: ["BR-MoE", "差分隐私", "交通分析"]
---

# BR-MoE: Budgeted Semantic Release for Privacy-Preserving Traffic Analytics

提出预算化语义发布BR-MoE，在固定隐私预算下由RL控制器选择专家摘要，理论满足事件级DP。

[阅读原文](https://arxiv.org/abs/2610.27026)

## 内容

arXiv:2610.27026v1 Announce Type: cross
Abstract: Traffic cameras support useful analysis, but their outputs can reveal private information. Replacing images with text reduces direct visual exposure. It does not place a formal bound on disclosure. The published reinforcement learning and mixture-of-experts framework refines scene descriptions through relevance, coverage, and brevity rewards. It does not account for repeated releases under a fixed privacy budget. This paper proposes budgeted semantic release as an extension of that framework. Four scene experts first process isolated video chunks. Their outputs are mapped to a fixed, bounded semantic schema. A reinforcement learning controller selects which expert summaries to release and how much privacy budget to spend. The controller uses public task requests and previous private releases. A separate privacy filter enforces the total budget. Calibrated noise is added before the summaries are converted to text. Under explicit chunk isolation and bounded-event assumptions, the complete release transcript satisfies an event-level differential privacy bound. The design also supports reuse of previous summaries without new disclosure. An evaluation protocol covers traffic utility, privacy attacks, release freshness, and computational cost. Illustrative tables show the intended reporting format. They do not establish empirical gains. The proposed contribution is a task-aware release interface with auditable privacy accounting for repeated traffic descriptions.
