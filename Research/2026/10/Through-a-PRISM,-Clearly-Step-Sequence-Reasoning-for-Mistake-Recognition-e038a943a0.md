---
title: "Through a PRISM, Clearly: Step-Sequence Reasoning for Mistake Recognition in Procedural Videos"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31117"
tags: ["PRISM", "流程误差识别", "隐马尔可夫"]
---

# Through a PRISM, Clearly: Step-Sequence Reasoning for Mistake Recognition in Procedural Videos

用语言接地视频片段并映射到HMM流程状态以识别步骤内容与顺序错误，语义角色标注提升Any-F1。

[阅读原文](https://arxiv.org/abs/2610.31117)

## 内容

arXiv:2610.31117v1 Announce Type: cross
Abstract: Procedural mistake recognition requires identifying deviations from valid multi-step activities. We study post-completion recognition from videos with benchmark-provided step boundaries. We introduce PRISM (Procedural mistake Recognition via Interpretable Semantic Modeling), which grounds video segments in language and maps their descriptions to procedural states using a lightweight hidden Markov model trained on correct executions. Reference alignment and semantic checks identify errors in step content and order. To support evaluation across heterogeneous benchmarks, we map dataset-specific annotations to four edit-based error types: insertion, deletion, substitution, and transposition. Across three benchmarks, we compare gold and VLM-generated descriptions in raw, semantic-role, and action-object forms. Decoder controls show consistent gains from the trained local decoder over nearest-candidate matching, with additional, dataset-dependent benefits from sequence decoding. Semantic role labeling improves Any-F1 in all six matched grounded comparisons, although the gains vary across datasets and do not translate into uniform improvements under separate configuration selection. These results establish language grounding as an effective interface for explicit procedural mistake reasoning and characterize the contributions of representation and decoding.
