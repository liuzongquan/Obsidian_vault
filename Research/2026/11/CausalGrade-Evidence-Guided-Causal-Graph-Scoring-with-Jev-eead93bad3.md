---
title: "CausalGrade: Evidence-Guided Causal Graph Scoring with Jev"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40692"
tags: ["因果图评分", "Jev判据", "CDFM"]
---

# CausalGrade: Evidence-Guided Causal Graph Scoring with Jev

提出CausalGrade，结合关联、条件依赖与方向性证据由Jev给出边级判断并聚合为图评分，500个图选择任务命中率54.4%。

[阅读原文](https://arxiv.org/abs/2610.40692)

## 内容

arXiv:2610.40692v1 Announce Type: cross
Abstract: Evaluating the structural quality of candidate causal graphs when the true causal structure is unknown is an important problem in applying causal discovery results. This paper proposes CausalGrade, a causal graph scoring method based on the probabilistic judgment model Jev. The method jointly provides Jev with evidence of association, conditional dependence, and directionality from observational data and edge probabilities produced by the causal discovery foundation model CDFM. Jev produces probabilistic judgments about direct causal edges, and a graph-level score is obtained by measuring the agreement between the adjacency structure of the graph under evaluation and these edge-level judgments. Across 300 synthetic datasets, the score exhibits a relatively strong negative correlation with structural error in all 20 combinations of four causal discovery algorithms and five variable counts, indicating that higher scores generally correspond to smaller structural errors. In 500 synthetic graph selection tasks, CausalGrade achieves a best-candidate hit rate of 54.4\%, exceeding the 48.4\% achieved by the Self-Compatibility metric \(\kappa\_G\), further supporting its ability to discriminate the structural quality of graphs under evaluation.
