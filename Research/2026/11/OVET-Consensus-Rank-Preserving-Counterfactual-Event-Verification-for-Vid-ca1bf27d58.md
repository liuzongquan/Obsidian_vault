---
title: "OVET-Consensus: Rank-Preserving Counterfactual Event Verification for Video Moment Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22637"
tags: ["OVET-Consensus", "视频时刻定位", "反事实验证"]
---

# OVET-Consensus: Rank-Preserving Counterfactual Event Verification for Video Moment Grounding

分析视频时刻检索的打分瓶颈，提出保序的反事实事件验证层，仅允许高置信首位覆盖，R1@0.5小幅提升。

[阅读原文](https://arxiv.org/abs/2611.22637)

## 内容

arXiv:2611.22637v1 Announce Type: new
Abstract: Modern video moment retrieval systems often propose windows that overlap the target event, yet still select the wrong one. We study this scorer bottleneck on QVHighlights with a fixed QD-DETR-derived temporal expert: the parent-aware temporal expert reaches 64.71 R1@0.5, while diagnostic oracles over the same candidate family reach 75.68 R1@0.5 within the parent-reranked pool and 94.97 R1@0.5 over the full 100-candidate evidence pool. We introduce OVET-Consensus, a rank-preserving counterfactual event verification layer that keeps the temporal expert's ranked list as the default and permits only high-confidence rank-1 overrides from a policy calibrated on held-out training videos. The verifier uses parent-aware interval evidence, structured Qwen3-VL event judgments, VideoLLaMA3 pairwise temporal signals, and dense temporal evidence, but never lets those signals freely reorder the top-K list. On QVHighlights validation, OVET-Consensus improves the parent-aware temporal expert from 64.71 to 65.35 R1@0.5 with a positive paired-bootstrap interval, while mAP is largely unchanged, from 42.67 to 42.74; it makes 20 overrides, with 15 helpful corrections and 3 harmful corrections. The results point to a practical constraint on verifier design: semantic compatibility is useful evidence, but temporal grounding still requires deciding where the event starts, changes, and ends inside a visually compatible scene.
