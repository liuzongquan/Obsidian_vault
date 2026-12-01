---
title: "Beyond Scores and Rankings: Diagnostic Fidelity for Efficient Multilingual Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40346"
tags: ["DiagAnchor", "多语言评测", "基准压缩"]
---

# Beyond Scores and Rankings: Diagnostic Fidelity for Efficient Multilingual Evaluation

提出诊断保真度指标与DiagAnchor方法，5%查询预算下弱项召回较最强基线提升9.0点。

[阅读原文](https://arxiv.org/abs/2611.40346)

## 内容

arXiv:2611.40346v1 Announce Type: cross
Abstract: Developing multilingual large language models requires repeated evaluation across languages and capabilities, making comprehensive benchmarking costly. Benchmark compression reduces this cost by estimating full-benchmark performance from a small subset of examples, but preserving overall scores and model rankings does not guarantee a reliable diagnosis of each model's weak capabilities. We propose diagnostic fidelity as a complementary criterion, measured by profile alignment and weakness recovery, and find that the methods that best preserve rankings do not necessarily best preserve diagnosis. We then introduce Diagnostic Anchor (DiagAnchor), which allocates queries across capability groups, selects representative items by source-model response patterns, and calibrates predictions for unqueried items from each target model's answers on these anchors. Averaged over eight multilingual benchmarks, DiagAnchor attains the highest profile alignment at query budgets of 1%, 5%, and 10%, and improves weakness Recall@3 over the strongest baseline by 3.9 and 9.0 percentage points at 5% and 10%. At a 5% query budget, DiagAnchor already exceeds the best baseline at 10% in both full-profile alignment and weakness Recall@3. DiagAnchor also outperforms the baselines on both diagnostic metrics at 5% and 10% when earlier models serve as sources for newer targets.
