---
title: "SignMatch: Matching Dictionary Signs to Continuous Sign Language Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.01886"
tags: ["SignMatch", "手语匹配", "原型嵌入"]
---

# SignMatch: Matching Dictionary Signs to Continuous Sign Language Video

提出SignMatch学习原型结构手语嵌入空间，将孤立字典视频映射其中以匹配连续手语实例，跨美英西手语基准优于先前方法。

[阅读原文](https://arxiv.org/abs/2609.01886)

## 内容

arXiv:2609.01886v2 Announce Type: replace
Abstract: The objective of this paper is to match dictionary sign videos to corresponding signs in continuous signing videos, where a match is defined by the visual similarity alone - the handshape and motion relative to the body. To achieve this, we learn a prototype-structured sign embedding space from continuous video annotated with signs, where each learnable prototype corresponds to a sign class. Isolated dictionary videos are then mapped into this sign space, enabling the matching between dictionary exemplars and continuous sign instances. This design supports direct dictionary-guided sign matching through embedding similarity and naturally extends to unseen signs using only dictionary exemplars. Experiments on ASL-Citizen dictionary retrieval, ChaLearn OSLWL dictionary-to-continuous sign matching, and using BOBSL's CSLR2 evaluation for automatic sign annotation demonstrate strong generalisation across datasets, tasks and sign languages. Without benchmark-specific supervision, the learned representation transfers effectively across American, British, and Spanish Sign Languages, outperforming prior methods on all three benchmarks. Project page: https://www.robots.ox.ac.uk/~vgg/research/signmatch/
