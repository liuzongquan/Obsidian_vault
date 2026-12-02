---
title: "WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34130"
tags: ["WorldPhy", "物理合理性", "机器人世界模型"]
---

# WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics

发布300任务、超1.2万人类标注的机器人世界模型物理合理性基准WorldPhy及奖励模型，评测13个前沿世界模型均难稳定满足细粒度物理约束。

[阅读原文](https://arxiv.org/abs/2611.34130)

## 内容

arXiv:2611.34130v2 Announce Type: replace-cross
Abstract: World models are increasingly used in robotics to improve the performance of embodied models. Compared with general-purpose video generation, robotics places more stringent requirements on world models. Generated videos must satisfy fine-grained physical constraints on robot motion and object interactions. However, existing world model benchmarks can overlook robotics specific physical details and struggle to assess them accurately. To address this problem, we introduce WorldPhy, a world model benchmark for accurate, fine-grained evaluation of physical plausibility in robotics. Our benchmark contains 300 tasks, each consisting of an initial-frame image and a task instruction, covering diverse robotics scenes, task categories, viewpoints, and robot configurations. We further collect over 12K high-quality human annotations, and use them to train WorldPhyReward to accurately provide scores and reasons across six fine-grained physical dimensions and an instruction-following dimension. Comparisons with general VLMs and existing reward models show that WorldPhyReward better aligns with human ratings. We system- atically evaluate 13 frontier open and closed-source world models. The results reveal that current world models struggle to consistently maintain fine-grained physical plausibility across different robotics scenarios. Our code is available at https://github.com/chuziyuan139/WorldPhy.
