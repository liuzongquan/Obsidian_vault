---
title: "ALOHA Lightning: Learning Fast and Precise Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21919"
tags: ["ALOHA Lightning", "双臂操作", "动觉示教"]
---

# ALOHA Lightning: Learning Fast and Precise Manipulation

提出ALOHA Lightning高速机器人操作学习系统，通过动觉示教采集近人类速度演示并结合测试时动作平滑，每任务50条演示下双臂任务成功率超80%。

[阅读原文](https://arxiv.org/abs/2611.21919)

## 内容

arXiv:2611.21919v1 Announce Type: cross
Abstract: Learning from human demonstrations has enabled robots to acquire a wide range of manipulation skills, but learned policies typically execute far slower than ordinary humans. This speed gap is mainly due to lack of an interface for collecting demonstration data at high speed, and the difficulty in training policies that can robustly execute high-speed motions. In this paper, we present ALOHA Lightning (Flash ALOHA), a system for learning fast and precise robotic manipulation. Our system uses kinesthetic teaching to intuitively collect near-human-speed demonstrations on a backdrivable bimanual platform, yielding natural and fast trajectories. We also present a learning pipeline that enables smooth high-speed execution through test-time action smoothing and aligns the visual data distribution between data collection and deployment with masking. Given 50 demonstrations for each task, ALOHA Lightning autonomously completes bimanual tasks such as ball tossing and catching, folding shorts, battery insertion, and bussing tables for over 80% success rates while close to human speed. Project website: https://flash-aloha.github.io/
