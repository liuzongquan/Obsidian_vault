---
title: "Sufficient Frame Subsets for Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25084"
tags: ["充分帧子集", "视频归因", "可解释性"]
---

# Sufficient Frame Subsets for Video Understanding

提出充分帧子集概念，找出掩掉其余帧仍能保持预测的紧凑帧集合，用于解释视频模型决策与失效。

[阅读原文](https://arxiv.org/abs/2610.25084)

## 内容

arXiv:2610.25084v1 Announce Type: new
Abstract: Understanding when during a video a model makes its critical observations is essential for interpreting video-understanding systems. However, existing attribution methods often spread evidence diffusely across near-duplicate frames. We introduce Sufficient Frame Subsets: compact sets of frames in which all other frames are masked, yet each subset independently preserves the model's prediction. We evaluate our method on two complementary benchmarks, UCF101 and Something-Something v2, using both CNN- and transformer-based architectures. Our results show that the proposed algorithm identifies highly compact and effective frame subsets for explaining model decisions. We also find that models capable of relying on a greater number of sufficient frame subsets tend to perform better, possibly because they are more robust, consistent with prior research. Finally, the extracted frame subsets help us analyze model failure cases, reveal which aspects of a video the model has learned to emphasize, and identify opportunities for improving future training procedures.
