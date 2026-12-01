---
title: "Do Language Models Rethink After Retraction? Characterizing Belief Revision Under Support Withdrawal"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37980"
tags: ["信念修正", "证据撤回", "LLM推理"]
---

# Do Language Models Rethink After Retraction? Characterizing Belief Revision Under Support Withdrawal

研究LLM在证据撤回后的信念修正，发现应保留结论时准确率从100%降至46.7%，微调可改善。

[阅读原文](https://arxiv.org/abs/2611.37980)

## 内容

arXiv:2611.37980v1 Announce Type: cross
Abstract: Large language models (LLMs) must revise their judgments when evidence changes, yet withdrawing support does not always require withdrawing the conclusion. Alternative evidence may still justify it, requiring LLMs to reconsider what remains. We evaluate this ability across a controlled selection task and three reasoning benchmarks, with cases requiring answer preservation or change. Across ten open-weight LLMs, support withdrawal frequently disrupts correct judgments. Even on the simple selection task, accuracy falls from 100% to 46.7% when the answer should remain unchanged, compared with 93.1% when it should change. Explicit reassessment instructions offer limited improvement, while targeted fine-tuning substantially improves post-retraction accuracy within each domain, with modest and variable gains across domains. Our findings expose a gap between reacting to support withdrawal and preserving justified conclusions, showing that targeted training can substantially reduce this gap.
