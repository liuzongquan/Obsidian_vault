---
title: "GUITestScape: Towards Open-set Evaluation on Exploratory GUI Testing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29532"
tags: ["GUITestScape", "GUI测试", "GUIJudge"]
---

# GUITestScape: Towards Open-set Evaluation on Exploratory GUI Testing

覆盖61个安卓应用508个缺陷的探索式GUI测试基准，并提出开放式过程评估器GUIJudge。

[阅读原文](https://arxiv.org/abs/2605.29532)

## 内容

arXiv:2605.29532v2 Announce Type: replace-cross
Abstract: Exploratory GUI testing is a particularly demanding setting for MLLM agents: without predefined test scripts, an agent must autonomously navigate an application and discover defects through its own interaction. However, current evaluation falls short on two fronts. First, existing benchmarks focus almost exclusively on interaction defects, leaving display defects outside the evaluation frame. Second, evaluation protocols are bound to predefined defect annotations, collapsing the testing process into a single end-state judgment that conflates qualitatively distinct failure modes. To address these challenges, we present GUITestScape, an interactive benchmark covering 61 real-world Android applications and 508 preset defects spanning interaction and display types, and introduce GUIJudge, an open-set evaluator that decomposes an agent's testing trajectory into independently diagnosable capabilities. Experimental results demonstrate that GUIJudge achieves reliable process-aware evaluation beyond predefined annotations, substantially outperforming all baselines. Benchmarking on GUITestScape further reveals that detection remains the critical bottleneck for existing models across both defect types, and that integrating GUIJudge's verifiers into existing agents significantly boosts their detection performance without retraining.
