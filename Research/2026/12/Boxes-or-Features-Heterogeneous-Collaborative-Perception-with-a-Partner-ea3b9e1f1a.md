---
title: "Boxes or Features? Heterogeneous Collaborative Perception with a Partner That Trains Only on Its Own Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01965"
tags: ["协同感知", "晚融合", "V2X-Real"]
---

# Boxes or Features? Heterogeneous Collaborative Perception with a Partner That Trains Only on Its Own Data

比较异构协同感知中框级晚融合与特征级融合，发现伙伴仅用自有数据训练时晚融合更优。

[阅读原文](https://arxiv.org/abs/2612.01965)

## 内容

arXiv:2612.01965v1 Announce Type: new
Abstract: In heterogeneous collaborative perception, a new agent (the partner) often joins a receiving vehicle (the ego) with only its own training data, because the two rarely record data together. We measure what the partner then adds to the ego's detections, splitting the vehicles by which agent sees them. On V2X-Real, late fusion, where the partner sends its detected boxes, scores at least as high as mainstream feature-level methods in full-range average precision (AP) in most agent pairs. On the vehicles that only the partner sees, the feature-level methods retain less than half of the partner's own AP, and late fusion retains about nine tenths; late fusion again retains more on UrbanIng-V2X. On the vehicles that both agents see, no feature-level method beats a LiDAR ego on its own. Late fusion pays with the partner's false positives on the vehicles that only the ego sees. We trace what the feature-level methods lose to two steps at the ego that the partner's own training never covers: the ego moves the partner's features onto its own grid, where they still describe boxes along the partner's axes, and its fusion network ranks the partner's true detections below false positives elsewhere. New methods should at least match late fusion over the full range and on the vehicles that the partner sees.
