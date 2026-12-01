---
title: "CAPTURE: Minimizing Watch Time for Reliable Temporal Video Grounding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38466"
tags: ["CAPTURE", "视频定位", "观看时长降35%"]
---

# CAPTURE: Minimizing Watch Time for Reliable Temporal Video Grounding

提出CAPTURE，用冻结定位模型概率与保形校准给出最短观看片段，平均观看时长较既有方法降约35%。

[阅读原文](https://arxiv.org/abs/2611.38466)

## 内容

arXiv:2611.38466v1 Announce Type: cross
Abstract: Video grounding models typically answer a text query with a single time span, without guaranteeing that it matches the requested moment. We ask how little of the video a person must watch to find a matching clip with a prescribed probability. Prior conformal grounding can widen an answer to contain the whole moment, although a viewer only needs footage containing one clip at the required temporal intersection-over-union (tIoU). We introduce CAPTURE, which uses a frozen grounder's probabilities over candidate spans to find short footage that contains such a clip. For tIoU of at least 0.5, its exact dynamic program guarantees minimum possible watch time at a given model coverage level. Conformal calibration on held-out examples then determines how much footage to return to meet the requested success rate. We establish marginal coverage and a high-probability watch-duration bound relative to an oracle with access to the true conditional distribution. A matching lower bound shows that the dependence on grounding-model errors is unavoidable in the worst case. Efficient heuristics retain the coverage guarantee when scoring all spans is impractical. Experiments on Charades-STA, QVHighlights and ActivityNet Captions show that CAPTURE, across six grounding backbones, achieves the prescribed tIoU coverage while reducing average watch duration by approximately 35% compared with prior methods. We release our code at https://github.com/aliasgerovs/capture.
