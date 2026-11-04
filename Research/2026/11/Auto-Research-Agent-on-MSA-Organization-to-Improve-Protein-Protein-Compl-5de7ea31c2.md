---
title: "Auto-Research Agent on MSA Organization to Improve Protein-Protein Complex Structure Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03183"
tags: ["AF3", "MSA设计", "蛋白复合物"]
---

# Auto-Research Agent on MSA Organization to Improve Protein-Protein Complex Structure Prediction

提出以冻结AlphaFold 3为黑箱的自主研究Agent按目标重设计MSA，在1015个界面上提升DockQ且序列用量减少约60%

[阅读原文](https://arxiv.org/abs/2611.03183)

## 内容

arXiv:2611.03183v2 Announce Type: replace
Abstract: Protein-complex structure prediction with AlphaFold 3 depends on MSA content, depth, and cross-chain pairing. Current pipelines apply uniform recipes, typically maximizing depth and pairing by species, yet even whether cross-chain pairing helps AF3 remains contested. We show that the value of both depth and pairing is strongly target-dependent, so no single recipe is optimal across interfaces. We introduce an autonomous agent that treats a frozen AF3 as a black-box experimental instrument. For each target, the agent formulates biological hypotheses, analyzes and reorganizes the MSA, and iteratively refines sequence selection and pairing using predictor label-free signals alone. On 1{,}015 protein--protein interfaces from three benchmarks released after AF3's training cutoff, the agent improves overall interface DockQ over AF3's default pipeline and fixed MSA recipes on every benchmark, while using on average 60\% fewer MSA sequences than the default. Gains are largest for inter-species heteromers, where species-based pairing is unreliable: mean DockQ increases from 0.465 to 0.612 on FoldBench and from 0.482 to 0.562 on HD439. The improvements arise from both sequence construction and pairing policy, including deliberate non-pairing. These results recast MSA design as a target-specific problem and show that an autonomous agent can adapt it at test time through biological reasoning and self-directed, confidence-guided experimentation.
