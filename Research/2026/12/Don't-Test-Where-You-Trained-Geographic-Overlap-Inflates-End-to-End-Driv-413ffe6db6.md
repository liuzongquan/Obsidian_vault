---
title: "Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28177"
tags: ["NAVSIMv1", "地理重叠", "驾驶评测"]
---

# Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores

指出NAVSIMv1测试场景89.6%与训练场景相距4米内，提出地理不相交划分，三个传感器模型在该划分上损失3.4-6.1 PDMS。

[阅读原文](https://arxiv.org/abs/2611.28177)

## 内容

arXiv:2611.28177v2 Announce Type: replace-cross
Abstract: In NAVSIMv1, the standard benchmark for end-to-end driving, $89.6\%$ of the test scenes lie within 4m of a training scene. We show that this geographic overlap inflates the reported scores. We propose a geographically disjoint split of NAVSIMv1 and an evaluation that compares models trained on either split on the same scenes, which neither has seen in training. All sensor-based models we test, DiffusionDrive, Latent TransFuser, and DrivoR, lose 3.4 to 6.1 PDMS points on these scenes, mainly by leaving the road and coming close to other objects, against 1.5 points for a baseline without sensors. The loss concentrates where a training drive of the original split passed the same place. At all other places, models trained on the original split are no better than those trained on the geographic split. Models trained on the original split predict road geometry that no camera can see. The gap persists when the auxiliary map loss is removed, so the models memorize locations even without being supervised to. On nuScenes, the geographic split cuts SparseDrive's mapping accuracy by $59\%$ and also degrades its planning. Driving scores on logged scenes thus partly measure how well a model remembers the test locations. We release the split to evaluate generalization to new places: https://github.com/w-poh/geosplit-navsim .
