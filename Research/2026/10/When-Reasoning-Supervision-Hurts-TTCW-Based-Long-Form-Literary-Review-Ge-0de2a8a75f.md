---
title: "When Reasoning Supervision Hurts: TTCW-Based Long-Form Literary Review Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.20364"
tags: ["TTCW", "文学评论生成", "推理监督"]
---

# When Reasoning Supervision Hurts: TTCW-Based Long-Form Literary Review Generation

构建26.4万篇长故事与14维TTCW评分的数据集，发现加入推理轨迹使完成率降至85.9-90.9%，失败样本中88.6%含语义重复循环。

[阅读原文](https://arxiv.org/abs/2605.20364)

## 内容

arXiv:2605.20364v2 Announce Type: replace
Abstract: Automatic evaluation of long-form literary writing remains challenging, particularly for creativity-related dimensions such as originality and flexibility. We address the lack of large-scale supervision for structured Torrance Test of Creative Writing (TTCW)-based evaluation by constructing a dataset of 263{,}911 long-form stories, each paired with scalar scores and meta-synthesised review comments across 14 TTCW-based dimensions. Using this dataset, we study whether reviewer-style reasoning traces improve structured literary review generation across Qwen3-4B, Qwen3-8B, and Nemotron-8B. Across all three models, no-trace supervision yields higher score imitation fidelity and near-complete report generation, whereas trace supervision reduces completion to $85.9$--$90.9\%$. Failure analysis shows that $88.6\%$ of failed reasoning generations contain semantic repetition loops inside the trace. These loops concentrate in particular story--criterion interactions and progressively harden after onset, while comparable repetition is rare in the supervision data. Our results suggest that, for long-form tasks requiring strictly structured outputs, explicit reasoning traces can introduce generation instability that outweighs their overall benefit.
