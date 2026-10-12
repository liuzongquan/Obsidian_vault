---
title: "EliteTable: Self-Improving Program Search for Executable Control Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12536"
tags: ["EliteTable", "程序搜索", "Gymnasium"]
---

# EliteTable: Self-Improving Program Search for Executable Control Policies

提出LLM引导的自改进程序搜索算法EliteTable，用定容高分方案表引导生成与重组，在六个Gymnasium控制任务上多数指标随代际提升。

[阅读原文](https://arxiv.org/abs/2610.12536)

## 内容

arXiv:2610.12536v1 Announce Type: new
Abstract: EliteTable is a self-improving program-search algorithm guided by large language models (LLMs) that uses a fixed-capacity table of high-scoring solutions to guide new proposals, edits of existing solutions, and remixes of several solutions. Performance was evaluated across six Gymnasium control tasks, each with ten generations and fifty candidate slots per generation. Each task was evaluated across ten independently initialized searches. Candidate-score medians rose between the first and final generations in all six tasks, and selected-winner search-score medians rose in five. In CartPole-v1, the selected winner reached the search-score ceiling in the first generation of all ten searches. All ten paired held-out endpoints improved in four of the six tasks. BipedalWalker-v3 and CarRacing-v3 improved without reaching their reporting targets. Six of ten Acrobot-v1 searches declined on held-out episodes, and the median paired change was negative. The results document improvement during program search and the transfer of selected-winner gains to new episodes in some tasks. Comparisons and ablations are needed to establish EliteTable's relative performance and the contributions of its components.
