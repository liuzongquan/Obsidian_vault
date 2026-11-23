---
title: "Tetris: Tile-level Sampling for Efficient and High-Fidelity Video Object Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25538"
tags: ["Tetris", "视频目标跟踪", "瓦片采样"]
---

# Tetris: Tile-level Sampling for Efficient and High-Fidelity Video Object Tracking

提出Tetris，用瓦片多边形数据模型与整数规划裁剪冗余检测调用，5%精度损失下吞吐最高提升17.4倍。

[阅读原文](https://arxiv.org/abs/2605.25538)

## 内容

arXiv:2605.25538v5 Announce Type: replace
Abstract: Track materialization converts raw videos into reusable object tracks that downstream queries can run against without rerunning tracking, but extracting those tracks efficiently and with high fidelity remains expensive. Prior systems reduce track materialization cost through temporal frame sampling, but aggressive sampling spaces each track's detection points too far apart to faithfully capture the object's actual trajectory. In stationary video, however, large portions of each frame contain no objects of interest, and different sampling rates can be used to extract tracks from the remaining regions. Leveraging this idea, we present Tetris, a high-throughput track-extraction system that decomposes videos into a tile-based polyomino data model, enabling fine-grained spatiotemporal pruning that reduces detector calls with minimal fidelity loss. Tetris implements track materialization in three steps: first, a classifier identifies relevant tiles and groups them into polyominoes. Then, it uses an integer linear program (ILP) to prune redundant polyominoes under a user-specified accuracy constraint, before packing the remaining polyominoes into canvases to minimize detector calls. Across 7 stationary-video datasets, Tetris stays within a 5% tracking accuracy loss as compared to a reference pipeline that processes every frame in its entirety, while prior systems exceed this bound on 3 of the 7 datasets. Moreover, with this 5% bound, Tetris achieves up to 17.4x higher throughput than prior systems, and up to 67.5x higher than the reference pipeline. Conversely, Tetris delivers up to 0.42 higher HOTA tracking accuracy than the best prior system at a matched throughput of 1000 FPS. The project page is at https://tetris-db.github.io .
