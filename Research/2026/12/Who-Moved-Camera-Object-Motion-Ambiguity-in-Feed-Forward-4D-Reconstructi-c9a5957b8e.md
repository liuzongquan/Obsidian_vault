---
title: "Who Moved? Camera-Object Motion Ambiguity in Feed-Forward 4D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40498"
tags: ["WhoMoved", "4D重建", "相机-物体歧义"]
---

# Who Moved? Camera-Object Motion Ambiguity in Feed-Forward 4D Reconstruction

发布WhoMoved-Bench，揭示前馈4D重建在单目视频中难以区分相机与物体运动。

[阅读原文](https://arxiv.org/abs/2611.40498)

## 内容

arXiv:2611.40498v1 Announce Type: new
Abstract: We introduce WhoMoved-Bench, a benchmark for a decision that every feed-forward 4D reconstruction model makes on every monocular video and that geometry cannot make for it: when the pixels move, who moved? Four synthetic axes with exact ground truth (rigid world, dominant mover, camera-attached foreground on a moving platform, rotation-dominant flight), a matched control in which a sphere covers the same pixels spinning and frozen on a fixed camera path, ambiguity partitions of six existing benchmarks, and real driving and egocentric sets with ground truth. Across fifteen released models, a learned prior resolves the ambiguity, separately for each output. Under a dominant mover the camera absorbs the object's motion: the spinning sphere raises the camera error over its frozen twin at every coverage, the camera's rotation error carries a component along the spin axis that reverses with the spin on fourteen of fourteen models, and an oracle-assisted classical estimator on the same static pixels recovers the camera throughout. On a moving platform the mask reads the physical frame on 16 to 78% of sequences and the camera on 37 to 85%. We propose a five-sequence data recipe with physical-frame labels and scope it against the simplest alternative: recalibrating MoRe's released threshold reaches the physical frame on up to 0.90 of real egocentric clips and the recipe's mask margin (0.35 against 0.34), training lifts the mover mask beyond the best threshold (IoU 0.43 against 0.34), three of four draws meet the pre-registered rate rule with no detected regression on six datasets, and the camera follows neither. The study was pre-registered; every deviation is a dated amendment.
