---
title: "Auditing Path-Specific Fairness Across Causal Discovery Algorithms: A Heart Failure Case Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.15926"
tags: ["因果发现", "路径公平性", "心衰数据"]
---

# Auditing Path-Specific Fairness Across Causal Discovery Algorithms: A Heart Failure Case Study

为心衰临床数据集建立专家因果图基准，审计不同因果发现算法在路径特定公平性与效用权衡上的差异。

[阅读原文](https://arxiv.org/abs/2603.15926)

## 内容

arXiv:2603.15926v2 Announce Type: replace-cross
Abstract: Causal discovery is increasingly applied to healthcare data, where the recovered relationships can encode biased pathways that propagate to downstream prediction. Path-specific fairness analysis, through direct, indirect, and spurious effect decompositions along with fairness-utility ratio assessment allows bias quantification and associated prediction cost. However, existing evaluations of causal discovery under fairness constraints have largely used non-clinical datasets and have not separated the contribution of confounders from that of mediators, leaving open how discovery-algorithm choice propagates through path-specific fairness to the utility trade-off in clinical settings. This work addresses that gap by establishing an expert-elicited causal graph benchmark for the heart failure clinical records dataset and tracing discovery algorithms through composite, per-variable fairness decompositions and fairness-utility ratio. ICA-LiNGAM achieves the lowest structural Hamming distance and highest recall, while GES achieves the highest precision. For path-specific effects, there was a 1.2 percentage-point difference in the mediated effect on ejection fraction on overall causal fairness between the original and discovered graphs. This ultimately led to variations in the fairness-utility ratio highlighting need for fine-grained evaluation. These results indicate that discovery-aware, path-specific fairness evaluation is consequential in clinical settings and warrants inclusion in routine auditing of clinical risk models.
