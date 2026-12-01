---
title: "SWGDN: Improving Gated Delta Networks with Sliding-Window Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33257"
tags: ["SWGDN", "线性注意力", "滑窗注意力"]
---

# SWGDN: Improving Gated Delta Networks with Sliding-Window Attention

用滑窗注意力替换Delta-Rule线性注意力中的短卷积，在340M参数规模下多基准优于原基线。

[阅读原文](https://arxiv.org/abs/2611.33257)

## 内容

arXiv:2611.33257v2 Announce Type: replace-cross
Abstract: Linear attention compresses historical context into a fixed-size recurrent state, reducing the computational and memory costs of long-sequence modeling. From the perspective of test-time regression (TTR), the state matrix can be viewed as an online-learned regression model, where keys and values serve as inputs and targets respectively, and queries are used to read from the model. From this perspective, the effectiveness of state learning depends not only on the update rule but also on how the key-value learning pairs used for state updates are constructed. While existing work has largely focused on how the state is updated and organized, we investigate how the learning pairs used for state updates are constructed. To this end, we propose Sliding-Window Gated DeltaNet (SWGDN), which replaces short convolutions in Delta-Rule linear attention with sliding-window attention to perform content-dependent local aggregation of projected queries, keys, and values. Our experiments show that SWGDN makes the key-value pairs used in consecutive updates more similar than the baseline. The local mixing strategy can be incorporated into any Delta-Rule-based linear attention architecture without changing its state update equations or chunkwise parallel algorithms. We apply this strategy to two Delta-Rule variants, GDN2 and KDA, at the 340M-parameter scale. Experimental results demonstrate that SWGDN outperforms the original Delta-Rule baselines across multiple benchmarks.
