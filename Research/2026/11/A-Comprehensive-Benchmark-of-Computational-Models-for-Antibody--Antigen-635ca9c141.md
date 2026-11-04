---
title: "A Comprehensive Benchmark of Computational Models for Antibody--Antigen Binding Affinity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.04235"
tags: ["AbBiBench", "抗体设计", "亲和力排序"]
---

# A Comprehensive Benchmark of Computational Models for Antibody--Antigen Binding Affinity

发布统一21.6万条测量的抗体抗原亲和力基准AbBiBench，对比20种方法且不做任务微调。

[阅读原文](https://arxiv.org/abs/2506.04235)

## 内容

arXiv:2506.04235v3 Announce Type: replace-cross
Abstract: Computational antibody design requires benchmarks that measure functional binding rather than similarity to natural sequences. Here we present AbBiBench, which treats the antibody--antigen complex as the evaluation unit and harmonizes 216,560 experimental measurements spanning 13 antibodies and 9 antigens. We compare 20 computational approaches without task-specific training or fine-tuning. The analyses show that global structure-conditioned inverse folding yields the strongest and most consistent affinity rankings, whereas antibody-specific fine-tuning does not consistently improve performance. Across models, rankings are more useful for prioritizing likely affinity gains than for excluding weak variants. In a subsequent case study, multi-objective evaluation of model-generated F045-092 CDR-H3 variants for H1N1 binding revealed a trade-off between predicted binding potential and evolutionary sequence plausibility; all 21 selected candidates produced H1-reactive ELISA signals. AbBiBench provides an open framework for developing and evaluating function-aware antibody design methods.
