---
title: "MobSys1-Bench: Benchmarking Decision Models for Next-Location Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01275"
tags: ["MobSys1-Bench", "下一地点预测", "决策模型"]
---

# MobSys1-Bench: Benchmarking Decision Models for Next-Location Prediction

发布MobSys1-Bench，含54,177个下一地点决策，评测17个决策模型；最佳模型Top-1为42.9%与63.1%，优于启发式。

[阅读原文](https://arxiv.org/abs/2612.01275)

## 内容

arXiv:2612.01275v1 Announce Type: new
Abstract: Next-location prediction is usually addressed by sequence models trained for one city or by large language models (LLMs) that generate the answer token by token. System One decision models offer a third route. Given a state and a finite set of keyed options, they return a probability for every option in a single forward pass, which suits the choice step of a predictor that first retrieves candidate places and then picks one. No benchmark yet measures how well they make this choice. We introduce MobSys1-Bench, 54,177 decisions built from Foursquare check-ins in New York and Tokyo (MobSys1-Semantic) and YJMob100K grid trajectories (MobSys1-Geo). Each decision offers K places retrieved from four sources estimated on training data only, plus a ''new or unseen place'' option that is correct whenever retrieval misses the true destination. We evaluate 17 decision models zero-shot against seven untrained heuristics. With K = 20, the best models rank the true place first in 42.9% (MobSys1-Semantic) and 63.1% (MobSys1-Geo) of the decisions where it is an option, ahead of every heuristic, especially on moves that do not follow from the current place. They rarely abstain, picking the unseen option in at most 16.7% of MobSys1-Semantic decisions although it is correct in 39.4%, yet their probability for it separates these decisions (AUROC 0.61-0.72). A threshold fitted in New York and applied unchanged to Tokyo raises top-1 accuracy by 9.0-24.4 percentage points. Decision models are thus effective rankers, and the open problems are retrieval recall and calibrated abstention. We release the benchmark and the evaluation code.
