---
title: "When Should an Agent Refresh? Adaptive Index Reuse for Efficient Long-Horizon Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01429"
tags: ["AIR", "动态稀疏注意力", "SWE-bench"]
---

# When Should an Agent Refresh? Adaptive Index Reuse for Efficient Long-Horizon Reasoning

提出AIR自适应索引复用，按Agent步骤调整刷新层数，SWE-bench Verified成功率升至32.4%。

[阅读原文](https://arxiv.org/abs/2611.01429)

## 内容

arXiv:2611.01429v1 Announce Type: cross
Abstract: Language agents read code, tool output, and dialogue in contexts that grow at every step. Dynamic sparse attention lets a small indexer choose the earlier tokens each query attends to, but the indexer still scores the whole prefix at every layer. Cross-layer reuse methods such as IndexCache rerun the indexer at only some layers, with one fixed pattern for every input. In an agent, the relevant evidence can change abruptly when a traceback or test result arrives, so fresh selections matter more at some steps than at others. We propose Adaptive Index Reuse (AIR), which keeps IndexCache's execution and learns, for each segment of an agent episode, how many layers refresh their selection. A small controller reads signals from completed computation and the latest tool event, chooses a pattern from a nested library, and learns from terminal task reward under an expected compute budget. On Qwen3-4B-Instruct-2507 with a 128K context, AIR improves success over the strongest static schedule at matched cost on SWE-bench Verified (27.0% to 32.4%), Terminal-Bench 2.0, and three $\tau^2$-bench domains, and it lowers time per successful task on all five. Across 50 backbone, context, and benchmark settings, it matches or exceeds that schedule in 44.
