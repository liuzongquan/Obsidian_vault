---
title: "Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05418"
tags: ["BISCUIT", "评分规则演化", "开放式任务"]
---

# Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks

提出BISCUIT双层框架协同演化候选解与评分量表，在五个基准60项任务上平均官方分数领先最强基线3分以上。

[阅读原文](https://arxiv.org/abs/2612.05418)

## 内容

arXiv:2612.05418v1 Announce Type: cross
Abstract: LLM-driven evolutionary search has achieved substantial progress on open-ended tasks with computable objectives. For non-verifiable open-ended tasks, however, solution quality cannot be measured directly, motivating the use of natural-language rubrics for evaluation. Defining an adequate rubric before search begins is difficult, as task descriptions may leave important quality dimensions unspecified. Even an initially useful rubric may lose discriminative power as the population improves: candidates can satisfy its criteria similarly well while still differing meaningfully in quality, a problem we refer to as the rubric ceiling. We introduce BISCUIT, a bilevel framework that co-evolves candidate solutions and their evaluation rubric. The search optimizes solutions under the current rubric. At fixed intervals, a proposer analyzes patterns in the scored population to locate criteria that have become uninformative, and an independent judge screens proposed modifications against external domain references, adopting revisions that maintain or improve rubric quality. The revised rubric then guides the next phase of search. We evaluate BISCUIT on 60 tasks from five benchmarks spanning professional writing, healthcare, legal practice, and financial analysis. Across two backbone models, BISCUIT achieves the highest average official score, outperforming the strongest evolutionary baseline by 3.4 and 3.1 points. The advantage persists at equal budget.
