---
title: "MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35688"
tags: ["MemJev", "视觉记忆", "机器人策略"]
---

# MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory

论文提出MemJev用固定大小递归状态保存视觉历史，RoboMME 16项任务平均成功率57.3%，决策中位耗时158毫秒。

[阅读原文](https://arxiv.org/abs/2611.35688)

## 内容

arXiv:2611.35688v1 Announce Type: new
Abstract: History-dependent embodied tasks require robots to remember past observations when choosing the next subgoal and target object. Once such a decision is made, a pretrained action policy can execute it from the current observation without retraining. The remaining challenge is to maintain and efficiently query a compact representation of the growing visual history at bounded cost. We present MemJev, a high-level memory system built on an open-source vision-language variant of Jev, a decision-making model. We train it to keep the visual history in a fixed-size recurrent state, and it scores candidate subgoals and objects in a single forward pass. Decision questions read temporary copies of this state alongside recent frames, keeping persistent history separate from decision queries. With fixed recent-window and candidate budgets, history storage and history-dependent computation per decision remain bounded independently of episode length. We train the model on decision questions and memory questions derived from RoboMME demonstrations. Across all 16 RoboMME tasks with a frozen low-level policy, MemJev achieves 57.3% mean success over three seeds, compared with 33.8% for Qwen-VL subgoals and 42.5% for MemER under the same policy and test episodes, while taking a median of 158 ms per decision, against more than 1 s for both methods, and keeping the history in a fixed-size memory as the episode grows longer.
