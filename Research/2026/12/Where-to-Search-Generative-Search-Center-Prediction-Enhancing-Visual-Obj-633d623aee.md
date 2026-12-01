---
title: "Where to Search? Generative Search Center Prediction Enhancing Visual Object Tracking Under Fast Motion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38586"
tags: ["WhereTrack", "目标跟踪", "快速运动"]
---

# Where to Search? Generative Search Center Prediction Enhancing Visual Object Tracking Under Fast Motion

用轨迹条件流匹配生成候选搜索中心并由强化学习选择，8个跟踪器AUC最高提升7.28%。

[阅读原文](https://arxiv.org/abs/2611.38586)

## 内容

arXiv:2611.38586v1 Announce Type: new
Abstract: Existing single-object trackers commonly rely on a local motion assumption, restricting target search to a fixed-size region centered at the previously estimated target position. While effective under moderate motion, this strategy becomes unreliable under fast target motion, as large inter-frame displacements may cause the target to move beyond the predefined search region. To address this limitation, we propose WhereTrack, a plug-and-play framework that dynamically generates and selects search centers to improve tracker robustness under fast motion. Specifically, WhereTrack first employs a trajectory-conditioned flow matching model to generate multiple candidate search centers, capturing diverse hypotheses of future target locations. Furthermore, a reinforcement learning-based policy integrates visual and motion features to select the most promising search center from these candidates. To address the scarcity of fast-motion sequences in existing tracking benchmarks, we introduce the Fast Motion Dataset (FMD), comprising 178 video sequences across 48 object categories, of which 81.5% exhibit fast target motion. Extensive experiments with 8 representative trackers across 6 benchmarks demonstrate that WhereTrack consistently improves tracking performance, achieving AUC improvements of up to 7.28% without requiring modifications or fine-tuning of the original trackers.
