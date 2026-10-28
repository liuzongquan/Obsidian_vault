---
title: "Beyond Parameter Protection: Fisher-Shaped EWC for Replay-Free Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37145"
tags: ["FS-EWC", "Fisher信息", "持续学习"]
---

# Beyond Parameter Protection: Fisher-Shaped EWC for Replay-Free Continual Learning

提出Fisher-Shaped EWC在邻域内最小化最坏情况Fisher迹并做轨迹模型合并，在无回放持续学习中优于EWC并改善稳定性-可塑性平衡。

[阅读原文](https://arxiv.org/abs/2610.37145)

## 内容

arXiv:2610.37145v1 Announce Type: cross
Abstract: In replay-free continual learning, Elastic Weight Consolidation (EWC) uses Fisher information matrix (FIM) to protect acquired knowledge by penalizing changes to historically important parameters. However, a local importance estimate at the retained solution does not in general characterize sensitivity after finite parameter displacement. This motivates controlling Fisher sensitivity over a neighborhood of potential future updates. We propose Fisher-Shaped EWC (FS-EWC), which extends the role of FIM from parameter protection to solution formation for future retention. During task learning, FS-EWC minimizes the worst-case empirical FIM trace within a prescribed neighborhood, explicitly favoring solutions that are less sensitive to bounded future displacement. At task completion, trajectory-based model merging constructs the retained solution from multiple optimization states rather than a single terminal iterate, after which FIM is estimated for subsequent consolidation. Experiments across multiple benchmarks show that FS-EWC improves performance over EWC, while controlled studies indicate a more favorable stability--plasticity balance and greater tolerance to parameter drift. These results suggest that effective knowledge retention requires both forming solutions with future retention in mind and protecting acquired knowledge.
