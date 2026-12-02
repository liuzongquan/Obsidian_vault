---
title: "TasteBench: Multimodal Benchmark for Sensory Prediction, from Molecules to Sustainable Foods"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02599"
tags: ["TasteBench", "感官预测", "可持续食品"]
---

# TasteBench: Multimodal Benchmark for Sensory Prediction, from Molecules to Sustainable Foods

提出TasteBench多模态感官预测基准，含21K+人类评价与15K风味分子，最佳模型成对准确率0.661。

[阅读原文](https://arxiv.org/abs/2610.02599)

## 内容

arXiv:2610.02599v2 Announce Type: replace
Abstract: Sustainable protein discovery lacks the fast computational proxies, analogous to molecular docking or density functional theory, that accelerate drug and materials discovery. Evaluating whether a novel food tastes like its animal-based target requires expensive human sensory panels, bottlenecking the design-build-test loop. We introduce TasteBench, a multimodal benchmark and privacy-preserving competition for sensory prediction, spanning two tasks: a food-level ranking task built on 21K+ human evaluations across 215 plant-based foods in 24 product categories, yielding 935 within-category ranking pairs, and a supporting molecular-level taste classification task over 15K flavor molecules. To enable rigorous interpretation of model performance, we characterize the ground truth: inter-rater agreement among panelists is low (Krippendorff's $\alpha = .077$), and the split-half reliability ceiling of panel-aggregated rankings is .825, establishing the range within which ML systems on this benchmark should be assessed. We evaluate baselines across four input modalities; on the same pairs panelists rated, the best model achieves .661 pairwise accuracy, competitive with the median individual panelist (.650), and .683 across all within-category pairs. TasteBench provides the evaluation infrastructure and baselines for measuring progress on computational screening for sustainable protein discovery.
