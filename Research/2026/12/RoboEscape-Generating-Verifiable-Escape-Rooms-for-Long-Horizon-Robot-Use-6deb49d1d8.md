---
title: "RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02012"
tags: ["RoboEscape", "机器人Agent", "逃逸房间"]
---

# RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents

提出可验证逃逸房间生成框架，评测11个模型的长程机器人任务，多房间逃逸率最高18.8%。

[阅读原文](https://arxiv.org/abs/2612.02012)

## 内容

arXiv:2612.02012v1 Announce Type: cross
Abstract: Evaluating robot-use agents on long-horizon tasks requires diverse physical environments with verifiable solutions and outcomes. We introduce RoboEscape, a framework for generating verifiable escape rooms for robot-use agents. To escape, an agent must explore rooms, discover and combine clues, operate physical mechanisms, and avoid irreversible mistakes. RoboEscape generates candidate levels by composing reusable mechanisms and validates them through symbolic planning and physical execution in Isaac Sim. The symbolic representation also enables automatic progress measurement and failure analysis. We evaluate 11 models over 560 scored attempts, with all models tested on 20 single-room levels and four on the full set of 100 levels across five difficulty tiers. The best observed escape rates are 60% on single-room levels and 18.8% on multi-room levels, revealing substantial challenges in long-horizon reasoning and physical interaction.
