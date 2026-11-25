---
title: "Linguistic and Argument Diversity in Synthetic Data for Function-Calling Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.17829"
tags: ["函数调用", "合成数据", "BFCL"]
---

# Linguistic and Argument Diversity in Synthetic Data for Function-Calling Agents

提出优化语言与参数多样性的合成数据生成方法，函数调用BFCL准确率提升7.4%。

[阅读原文](https://arxiv.org/abs/2601.17829)

## 内容

arXiv:2601.17829v2 Announce Type: replace-cross
Abstract: The construction of function calling agents has emerged as a promising avenue for extending model capabilities. A major challenge for this task is obtaining high quality diverse data for training. Prior work emphasizes diversity in functions, invocation patterns, and interaction turns, yet linguistic diversity of requests and coverage of arguments (e.g., \texttt{city\\_name}, \texttt{stock\\_ticker}) remain underexplored. We propose a method that generates synthetic datasets via optimizing general-purpose diversity metrics across both queries and arguments, without relying on hand-crafted rules or taxonomies, making it robust to different usecases. We demonstrate the effectiveness of our technique via both intrinsic and extrinsic testing, comparing it to SoTA data generation methods. We show a superiority over baselines in terms of diversity, while keeping comparable correctness. Additionally, when used as a training set, the model resulting from our dataset exhibits superior performance compared to analogous models based on the baseline data generation methods in out-of-distribution performance. In particular, we achieve an $7.4\%$ increase in accuracy on the BFCL benchmark compared to similar counterparts.
