---
title: "TRIAGE: Evaluating Prospective Metacognitive Control in LLMs under Resource Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13414"
tags: ["TRIAGE", "元认知控制", "token预算"]
---

# TRIAGE: Evaluating Prospective Metacognitive Control in LLMs under Resource Constraints

提出TRIAGE，评测模型在token预算下自主选择、排序与分配算力的前瞻元认知控制，发现前沿与开源模型均存在明显差距。

[阅读原文](https://arxiv.org/abs/2605.13414)

## 内容

arXiv:2605.13414v2 Announce Type: replace
Abstract: Deploying language models as autonomous agents requires more than per-task accuracy: when an agent faces a queue of problems under a finite token budget, it must decide which to attempt, in what order, and how much compute to commit to each, all before any execution feedback is available. This is the prospective form of metacognitive control studied for decades in human cognition, yet whether language models possess it remains largely untested. We introduce TRIAGE, an evaluation framework in which a model receives a task pool and a token budget calibrated to its own baseline cost, and commits to a single ordered plan that jointly encodes selection, sequencing, and per-problem allocation. Plans are scored against an oracle built from the measured solvability and token costs of the model, using triage efficiency normalized between random and oracle performance, together with normalized regret relative to the oracle. We evaluate frontier and open-source models, with and without reasoning enabled, across competition mathematics, graduate-level science, code generation, and expert multidisciplinary knowledge, and find that current language models exhibit substantial gaps in prospective metacognitive control, revealing a previously unmeasured capability dimension with direct implications for resource-efficient agent deployment.
