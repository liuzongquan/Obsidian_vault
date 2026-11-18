---
title: "SimAI: Mechanistic User Simulation through Psychological Network Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21808"
tags: ["用户模拟", "心理网络", "PSYCHE"]
---

# SimAI: Mechanistic User Simulation through Psychological Network Models

提出基于心理网络机制的用户模拟框架与PSYCHE数据集，在临床培训场景获专家最高评分。

[阅读原文](https://arxiv.org/abs/2611.21808)

## 内容

arXiv:2611.21808v1 Announce Type: cross
Abstract: Realistic user simulation enables the study of human interactions when direct experimentation is costly or potentially harmful. However, existing simulators largely overlook the psychological mechanisms that drive user behavior. We introduce SimAI, a framework for mechanistic user simulation that models how psychological factors interact to shape user responses. To overcome the challenge of supervising open-ended behavior, we propose a graph reconstruction objective that provides graph-level rewards based on how well simulated conversations reflect the underlying psychological relationships. To support this approach, we construct PSYCHE, a dataset of 18,576 profile-network pairs derived from 516 psychotherapy cases. Automatic evaluations show that SimAI achieves greater simulation and behavioral diversity than existing patient simulators while maintaining strong profile alignment. In an interactive study with 30 mental-health professionals and trainees, SimAI receives the highest average ratings for conversational authenticity, realistic help-seeking behavior, and clinical training utility. Beyond simulation quality, SimAI enables realistic clinical training and uncovers safety failures in prolonged AI interactions with vulnerable users. Code is available at https://github.com/behavioral-data/ANGEL-UserSim.
