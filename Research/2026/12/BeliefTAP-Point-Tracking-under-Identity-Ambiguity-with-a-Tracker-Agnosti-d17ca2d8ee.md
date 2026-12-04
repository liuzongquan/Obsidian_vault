---
title: "BeliefTAP: Point Tracking under Identity Ambiguity with a Tracker-Agnostic Learnable Belief Filter"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04592"
tags: ["BeliefTAP", "点跟踪", "身份歧义"]
---

# BeliefTAP: Point Tracking under Identity Ambiguity with a Tracker-Agnostic Learnable Belief Filter

提出跟踪器无关的可微贝叶斯信念滤波器BeliefTAP，缓解身份歧义，缩小16–31%的oracle差距。

[阅读原文](https://arxiv.org/abs/2612.04592)

## 内容

arXiv:2612.04592v1 Announce Type: new
Abstract: Point trackers lose the identity of the queried point when several points match it about equally well, because they commit to one candidate per frame. We define this identity ambiguity as non-unique feature correspondence, with three types: look-alike capture, re-acquisition after occlusion and membership on the boundary between surfaces. We introduce AmbiTAP, a synthetic suite that isolates each type, and show that four state-of-the-art trackers lose identity although the target is among the candidates in most frames. We propose BeliefTAP, a tracker-agnostic differentiable belief filter on top of any frozen tracker: a Bayes filter over position and visibility on a grid keeps the tracker's point and the candidates of a cost volume as weighted hypotheses, a learned motion model propagates the belief and a set transformer weighs the measurements, so that evidence accumulates online until it decides. Trained end to end with exact backpropagation through time, BeliefTAP closes 16 to 31% of each tracker's gap to an oracle that picks the best of these hypotheses in every frame, pooled over in- and out-of-distribution settings of AmbiTAP, and on existing benchmarks never used for training it raises $\delta^{16}$ by up to 6.2 pp, closing up to 36% of the oracle gap on ambiguous frames, without retraining the tracker.
