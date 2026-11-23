---
title: "MAWAM: A Multi-Agent World-Action Model for Coordinated Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25105"
tags: ["MAWAM", "多机器人协同", "世界动作模型"]
---

# MAWAM: A Multi-Agent World-Action Model for Coordinated Manipulation

提出多智能体世界-动作模型联合生成各机器人视角与动作块，真机三任务平均成功率67.8%。

[阅读原文](https://arxiv.org/abs/2611.25105)

## 内容

arXiv:2611.25105v2 Announce Type: replace-cross
Abstract: Every move in a robot team changes the world in which its teammates must act. Coordinated manipulation therefore calls for predicting the team's actions together with the physical future they jointly create. We introduce MAWAM, a multi-agent world-action model that jointly generates each robot's future views and executable action chunks in a single sample. Built from a pretrained single-robot world-action backbone, MAWAM jointly denoises all robots' action and future-view tokens through cross-agent attention, while preserving a separate control interface for each robot. MAWAM achieves the highest success on all three real-robot tasks (laundry-bag collection, bath-towel folding, and umbrella handover), with 67.8% mean success, 18.9 percentage points above MA-VLA trained on the same demonstrations and cameras. In simulation, MAWAM reaches 90.3% mean success on eight tasks with teams of up to four arms. Ablations show that cross-agent attention and team-stage future-video supervision both improve coordinated control: without attention, a four-arm relay falls from 95.0% to 39.0%, and without this supervision, Place Food falls from 78.0% to 47.0%.
