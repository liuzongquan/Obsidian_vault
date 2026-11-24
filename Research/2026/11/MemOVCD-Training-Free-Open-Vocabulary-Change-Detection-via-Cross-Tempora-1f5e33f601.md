---
title: "MemOVCD: Training-Free Open-Vocabulary Change Detection via Cross-Temporal Memory Reasoning and Global-Local Adaptive Rectification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.26774"
tags: ["MemOVCD", "变化检测", "开放词汇"]
---

# MemOVCD: Training-Free Open-Vocabulary Change Detection via Cross-Temporal Memory Reasoning and Global-Local Adaptive Rectification

提出免训练MemOVCD，将开放词汇变化检测转为跨时相记忆条件推理，并做全局-局部自适应校正。

[阅读原文](https://arxiv.org/abs/2604.26774)

## 内容

arXiv:2604.26774v2 Announce Type: replace-cross
Abstract: Open-vocabulary change detection (OVCD) seeks to identify semantic changes in bi-temporal remote sensing imagery with text-specified target categories. Representative foundation-model pipelines decode the two timestamps independently before comparing their predictions, leaving cross-temporal evidence unavailable to semantic decoding. Moreover, current patch-wise inference can undermine global semantic continuity, yielding fragmented predictions. To address these limitations, we put forward MemOVCD, a training-free framework which reformulates OVCD as cross-temporal memory-conditioned inference. Specifically, MemOVCD casts bi-temporal analysis as a bidirectional two-frame tracking problem and exploits the memory mechanism of video SAM to propagate semantic candidate regions across timestamps. Their features are pooled and averaged into a local exemplar token. Subsequently, a shared memory, whose number of prototypes is determined by local-exemplar availability, aggregates regional features from the unlabeled target collection. The local and shared tokens are then jointly used to condition the subsequent semantic segmentation. We further devise a global-local adaptive rectification strategy, which adaptively fuses local and global predictions to compensate for incomplete spatial support when processing large images while preserving fine-grained details. MemOVCD and its inductive variant L-MemOVCD show favorable performance on five benchmarks, and ablations and analyses further validate its effectiveness under evaluated settings. Our code will be publicly available.
