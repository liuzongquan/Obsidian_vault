---
title: "RecRSI: Mechanism-Guided Discovery of Recommendation Algorithms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02487"
tags: ["RecRSI", "推荐算法", "机制假设"]
---

# RecRSI: Mechanism-Guided Discovery of Recommendation Algorithms

RecRSI用机制假设组织LLM算法发现流程，四个数据集上NDCG@5平均相对提升8.48%。

[阅读原文](https://arxiv.org/abs/2611.02487)

## 内容

arXiv:2611.02487v1 Announce Type: cross
Abstract: Improving recommendation algorithms for the Web requires coordinating interacting design choices and learning from experiments. We present RecRSI, an LLM-based research framework that uses mechanism hypotheses to organize algorithm discovery. Each hypothesis links a proposed mechanism change to a reference design, a rationale, and an expected observation. MechSpace derives implementable primitives and composition rules from the task source; Research Line uses this space and prior evidence to develop and test hypotheses; Mechanism Feedback carries outcomes and their design context into subsequent research. This organization makes each experiment inform which mechanisms to develop, revise, or combine next. Across four initial recommenders and four datasets, RecRSI yields average relative improvements of 8.48% in NDCG@5 and 6.88% in HR@5 over the initial algorithms, and 2.60% and 2.20%, respectively, over the strongest competing result for each setting and metric. Component and process studies link these gains to coordinated mechanism choices and evidence-guided follow-up. Our code is publicly available at https://github.com/DynamisG210/RecRSI.
