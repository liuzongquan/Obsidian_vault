---
title: "Harness Tax for GUI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36377"
tags: ["Harness Tax", "GUI Agent", "评测框架"]
---

# Harness Tax for GUI Agents

论文揭示GUI Agent跨harness性能大幅下降的Harness Tax，提出含126种配置的Harness^2框架与Harness指数，仅换动作接口即可令两模型排名反转。

[阅读原文](https://arxiv.org/abs/2611.36377)

## 内容

arXiv:2611.36377v1 Announce Type: new
Abstract: Graphical user interface (GUI) agents automate tasks across desktop applications through a harness that mediates observations, actions, and interaction history. Despite growing emphasis on increasingly challenging GUI tasks and stable performance across heterogeneous harnesses, cross-harness robustness has yet to be systematically benchmarked. In this paper, we first reveal a Harness Tax: substantial performance degradation when a fixed model is switched from a customized harness to another. To investigate this sensitivity, we introduce $Harness^2$, a configurable and composable evaluation framework supporting 126 harness configurations across action interfaces, output protocols, and observation--history representations. We also propose the Harness Index (HI) to jointly summarize mean performance and cross-harness variability. Experiments with eight open-weight and closed-source models reveal model-specific interface preferences and lower mean scores under history compression. In an exploratory comparison on 55 fixed tasks, changing only the action interface produces score shifts exceeding 50 percentage points in opposite directions for two models, reversing their ranking. We further examine two mitigation strategies: validation feedback allows the model to recover from the vast majority of format errors within the retry limit, and supervised fine-tuning improves mean scores across all evaluated component settings. We hope these findings motivate evaluation and training across diverse harnesses as a step toward harness-agnostic GUI agents and reliable deployment.
