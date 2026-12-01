---
title: "When Does an E(2)-Steerable CNN Guarantee Invariant Galaxy Classification?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39898"
tags: ["E(2)等变CNN", "星系分类", "不变性"]
---

# When Does an E(2)-Steerable CNN Guarantee Invariant Galaxy Classification?

分析E(2)可操纵CNN为何不保证旋转不变，指出平铺头部与填充导致翻转，并给出精确D4读出。

[阅读原文](https://arxiv.org/abs/2611.39898)

## 内容

arXiv:2611.39898v1 Announce Type: cross
Abstract: Rotating a radio-telescope cutout does not change the galaxy in it, so an $E(2)$-steerable classifier is expected to keep its label. In Scaife and Porter's released MiraBest model, roughly one galaxy in ten changes class anyway. Its dense head flattens a spatial grid, so it can weight positions that a rotation swaps differently; padding $150^2$ cutouts by one pixel also shifts the pre-decimation grid from odd to even before stride-two pooling, raising the relative error at the first pooling layer from $1.07\times 10^{-7}$ to 24.9%. On MiraBest ($N=833$, five-fold CV), flattened models flip on 9.8-12.5% of galaxies under the eight quarter-turns and reflections ($D\_4$; worst-case accuracy 84.4%), while global average pooling removes every flip but costs 5.2-10.2 pp. In between, compact exact-$D\_4$ readouts with $113.7\times$ fewer head weights reach 89.7-91.8% in one pass with zero exact flips under longer training. Their weak point is position: after a 12-pixel zero-padded cardinal shift, fixed-centre masks lose 12.7-27.5 pp. Letting the same smooth Gaussian rings follow the activation centroid keeps exact $D\_4$ invariance and holds accuracy at 89.7-90.1% across 0-12-pixel shifts, $11.5\pm 2.2$ pp above fixed-centre rings at 12 pixels.
