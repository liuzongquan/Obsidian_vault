---
title: "Decision-FLIP: Pruning 3D Occupancy Models by Counting Flipped Voxel Decisions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.20917"
tags: ["Decision-FLIP", "3D占用模型", "剪枝"]
---

# Decision-FLIP: Pruning 3D Occupancy Models by Counting Flipped Voxel Decisions

提出Decision-FLIP，通过统计移除槽位后翻转的体素决策来剪枝3D占用模型，削减12%至79%槽位且mIoU损失至多0.18。

[阅读原文](https://arxiv.org/abs/2610.20917)

## 内容

arXiv:2610.20917v2 Announce Type: replace
Abstract: Many 3D occupancy models predict a driving scene through a fixed set of learned slots: Gaussians in models such as GaussianFormer, mask queries in models such as OccFormer. The number of slots is set by hand, and the modules that process them, which we call slot-dependent, pay for every slot on every frame. We ask which slots can be removed from a trained model without changing its predictions. Decision-FLIP scores each slot by how many voxels change their predicted class when that slot is removed, averaged over a few hundred unlabeled frames. Because the readout is a sum over slots, a slot is removed by subtracting its contribution from the cached output, so scoring needs one forward pass per frame and no rerun per slot. Otsu's threshold on the log scores chooses how many slots to keep, and the others are deleted from the checkpoint. No labels or retraining are needed, and the smaller model runs with unmodified code. On four Gaussian models and OccFormer, Decision-FLIP removes 12-79% of the slots and cuts the latency of the slot-dependent modules by 7-42% and peak memory by up to 25%, at a cost of at most 0.18 mIoU. At the selected slot counts, its ranking is the best or tied for best on every model, whereas opacity, activity, and magnitude each collapse on at least one. The end-to-end saving grows as slot-independent modules such as the image backbone are made faster.
