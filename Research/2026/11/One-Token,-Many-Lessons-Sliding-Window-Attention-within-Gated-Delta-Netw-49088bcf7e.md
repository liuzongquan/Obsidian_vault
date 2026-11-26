---
title: "One Token, Many Lessons: Sliding-Window Attention within Gated Delta Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33257"
tags: ["SWGDN", "线性注意力", "DeltaNet"]
---

# One Token, Many Lessons: Sliding-Window Attention within Gated Delta Networks

提出SWGDN用滑动窗口注意力构造键值学习对，可植入GDN2和KDA等Delta-Rule线性注意力，多基准优于原基线。

[阅读原文](https://arxiv.org/abs/2611.33257)

## 内容

arXiv:2611.33257v1 Announce Type: cross
Abstract: Linear attention compresses historical context into a fixed-size recurrent state, reducing the computational and memory costs of long-sequence modeling. From the perspective of test-time regression (TTR), the state matrix can be viewed as an online-learned regression model, where keys and values serve as inputs and targets respectively, and queries are used to read from the model. From this perspective, the effectiveness of state learning depends not only on the update rule but also on how the key-value learning pairs used for state updates are constructed. While existing work has largely focused on how the state is updated and organized, we investigate how the learning pairs used for state updates are constructed. To this end, we propose Sliding-Window Gated DeltaNet (SWGDN), which replaces short convolutions in Delta-Rule linear attention with sliding-window attention to perform content-dependent local aggregation of projected queries, keys, and values. Our experiments show that SWGDN makes the key-value pairs used in consecutive updates more similar in both GDN2 and KDA. In SWGDN, carrying information from the same token across updates can help the recurrent state reinforce a previously learned association. The local mixing strategy can be incorporated into any Delta-Rule-based linear attention architecture without changing its state update equations or chunkwise parallel algorithms. We apply this strategy to two Delta-Rule variants, GDN2 and KDA, and experimental results demonstrate that SWGDN outperforms the original Delta-Rule baseline across multiple benchmarks.
