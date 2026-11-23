---
title: "SiMDex: Mining Similar Egocentric Videos for Cross-Embodiment Dexterous Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04196"
tags: ["SiMDex", "第一视角视频", "灵巧操作"]
---

# SiMDex: Mining Similar Egocentric Videos for Cross-Embodiment Dexterous Manipulation

提出SiMDex，将人类数据选择建模为推荐问题；仅用149万挖掘样本将VLA灵巧操作成功率从47.7%提升至61.7%。

[阅读原文](https://arxiv.org/abs/2608.04196)

## 内容

arXiv:2608.04196v3 Announce Type: replace-cross
Abstract: Recent years have witnessed an explosive trend of scaling ego-centric human videos for robot manipulation, yet it remains unclear which data actually benefits dexterous manipulation. We present SiMDex, a similarity-based data mining framework that casts human data selection for VLA post-training in dexterous manipulation as a recommendation problem. For each robot demonstration, SiMDex runs a recall-ranking-re-ranking cascade over ~32M egocentric human samples: two stages, recall and ranking, select a task-relevant subset in a morphology-agnostic action space, and re-ranking verifies it on pixels, with no change to VLA architecture or training. Against a strong baseline trained with an equal amount of randomly sampled human data, SiMDex uses only ~1.49M mined samples (<5% of the pool) yet improves the overall success rate from 47.7% to 61.7%, showing that selective curation outperforms indiscriminate data mixing.
