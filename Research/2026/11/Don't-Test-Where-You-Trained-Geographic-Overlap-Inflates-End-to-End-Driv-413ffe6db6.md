---
title: "Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28177"
tags: ["NAVSIMv1", "地理重叠", "端到端驾驶"]
---

# Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores

发现NAVSIMv1测试场景与训练场景地理重叠导致分数虚高，提出地理不相交划分评估泛化。

[阅读原文](https://arxiv.org/abs/2611.28177)

## 内容

arXiv:2611.28177v1 Announce Type: cross
Abstract: In NAVSIMv1, the standard benchmark for end-to-end driving, $89.6\%$ of the test scenes lie within 4m of a training scene. We show that this geographic overlap inflates the reported scores. We propose a geographically disjoint split of NAVSIMv1 and an evaluation that compares models trained on either split on the same scenes, which neither has seen in training. All sensor-based models we test, DiffusionDrive, Latent TransFuser, and DrivoR, lose 3.4 to 6.1 PDMS points on these scenes, mainly by leaving the road and coming close to other objects, against 1.5 points for a baseline without sensors. The loss concentrates where a training drive of the original split passed the same place. At all other places, models trained on the original split are no better than those trained on the geographic split. Models trained on the original split predict road geometry that no camera can see. The gap persists when the auxiliary map loss is removed, so the models memorize locations even without being supervised to. On nuScenes, the geographic split cuts SparseDrive's mapping accuracy by $59\%$ and also degrades its planning. Driving scores on logged scenes thus partly measure how well a model remembers the test locations. We release the split to evaluate generalization to new places.
