---
title: "Physics as the label for measuring and correcting materials reasoning in multimodal models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.12181"
tags: ["MatPCR", "物理一致性", "材料推理"]
---

# Physics as the label for measuring and correcting materials reasoning in multimodal models

提出无标注基准用六类程序化物理约束检验多模态模型推理链中数值的物理可接受性，九个模型PCR在0.556-0.778。

[阅读原文](https://arxiv.org/abs/2609.12181)

## 内容

arXiv:2609.12181v2 Announce Type: replace
Abstract: Vision-language and language models increasingly interpret materials data, yet most benchmarks score final answers rather than whether the quantities a model states while reasoning obey established physical constraints. We introduce MatPCR, a label-free benchmark that uses six programmatic oracle families spanning diffraction geometry, microscopy scale, Raman peak structure, and Materials Project-grounded checks of near-hull stability, computed band-gap class, and net magnetization to test the physical admissibility of each checkable quantity a reasoning chain states, summarized as the Physical-Consistency Rate (PCR). The oracles are necessary-condition checks; their precision is audited by human review with interval estimates, and their recall on real responses is not assumed. Across nine models and 4,334 checkable records, overall PCR ranges from 0.556 to 0.778, and paired item-level tests separate only differences larger than about 0.07. Constraint-Grounded Self-Verification reduces oracle-detected violations in all four tested models; paired before-after scoring shows that it also raises answer correctness, but that most revisions which clear the oracle move to an admissible rather than an exact value. An open verifier reaches ROC AUC = 0.850 in distribution, varies strongly across constraint families, and does not transfer at a useful level to any held-out constraint family. An exact identity quantifies how oracle error displaces the reported PCR.
