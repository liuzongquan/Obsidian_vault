---
title: "Flash ALOHA: Learning Fast and Precise Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21919"
tags: ["Flash ALOHA", "双臂操作", "高速抓取"]
---

# Flash ALOHA: Learning Fast and Precise Manipulation

通过动觉示教与动作分块平滑实现接近人类速度的双臂操作，抛接球等任务成功率超80%。

[阅读原文](https://arxiv.org/abs/2611.21919)

## 内容

arXiv:2611.21919v2 Announce Type: replace-cross
Abstract: Learning from human demonstrations has enabled robots to acquire a wide range of manipulation skills, but learned policies typically execute far slower than ordinary humans. This speed gap is mainly due to lack of an interface for precisely collecting demonstration data at high speed, and the difficulty in training policies that can robustly execute high-speed motions. In this paper, we present Flash ALOHA (ALOHA Lightning), a practical system for learning fast and precise robotic manipulation. Our system uses kinesthetic teaching to intuitively collect accurate and near-human-speed demonstrations on a backdrivable bimanual platform, yielding natural and fast trajectories. Our learning pipeline consists of two components: a lightweight smoothing algorithm to address tracking instabilities produced by action chunking, and for visual alignment we mask out the operator visible in the camera views. Given 50 demonstrations for each task, Flash ALOHA autonomously completes bimanual tasks such as ball tossing and catching, folding shorts, battery insertion, and bussing tables at over 80% success rates while close to human speed. Project website: https://johnyao93.github.io/flash-aloha/
