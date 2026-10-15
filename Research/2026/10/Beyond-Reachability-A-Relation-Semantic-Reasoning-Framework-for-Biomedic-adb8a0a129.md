---
title: "Beyond Reachability: A Relation-Semantic Reasoning Framework for Biomedical Multi-hop QA"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19754"
tags: ["ReSemReason", "生物医学多跳QA", "关系语义推理"]
---

# Beyond Reachability: A Relation-Semantic Reasoning Framework for Biomedical Multi-hop QA

针对生物医学多跳QA的reachable-but-invalid问题，提出ReSemReason，共享问题诱导的关系schema分布并用关系条件注意力选择证据，在BioHopR、PrimeKGQA、MedReason上改善答案排序。

[阅读原文](https://arxiv.org/abs/2610.19754)

## 内容

arXiv:2610.19754v1 Announce Type: new
Abstract: Biomedical multi-hop reasoning over knowledge graphs requires identifying a semantically valid relation sequence that supports the answer. Existing methods can retrieve correct answers, yet often rank them poorly within a large pool of seemingly relevant candidates. Even when a correct answer is retrieved, its associated evidence and reasoning path may fail to support the relation composition required by the question. We term this disconnect between answer reachability and evidential validity the reachable-but-invalid problem. We present ReSemReason, which shares a question-induced distribution over typed, directed relation schemas between candidate discovery and evidence selection. Schema compatibility guides graph search; ReSemAttn then uses relation-conditioned key/value projections and an uncertainty-weighted path prior to attend to candidate-specific evidence. A separate absolute-support score complements normalized attention when all retrieved paths are weak. The reported experiments on BioHopR, PrimeKGQA, and MedReason show improvements in answer ranking and answer-set quality. Path-discrimination analyses examine the distinction between endpoint correctness and evidential support. We also specify matched controls for search, attention, and schema uncertainty.
