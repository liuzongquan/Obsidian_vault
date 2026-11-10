---
title: "Task-Critical Part Alignment Improves Imitation of Object Interactions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10664"
tags: ["DINOBot", "模仿学习", "RANSAC"]
---

# Task-Critical Part Alignment Improves Imitation of Object Interactions

在DINOBot中引入RANSAC离群剔除与任务关键区域对齐，真实操作任务成功率较基线提升13.8%。

[阅读原文](https://arxiv.org/abs/2611.10664)

## 内容

arXiv:2611.10664v1 Announce Type: cross
Abstract: This paper presents enhancements to the DINOBot framework for imitation learning of object-object interactions. We introduce two key contributions aimed at improving the accuracy and efficiency of alignment in imitation-based robotic tasks. First, we integrate RANdom SAmple Consensus (RANSAC) for outlier rejection during the alignment phase, effectively mitigating the impact of noisy depth data and spurious feature matches. This improves robustness when transferring demonstrations to real-world applications. Second, we refine the semantic correspondence process by focusing on task-relevant interaction regions, ensuring that the learned representation prioritizes critical object features that influence successful manipulation. We evaluated our approach in a range of real-world manipulation tasks, including picking, insertion, shaking, and pouring, using a robotic system. The experimental results demonstrate an overall improvement of 13.8% in task success rates compared to the baseline, along with faster convergence in the alignment process. These results highlight the effectiveness of our enhancements in improving precision and efficiency for object-object interaction imitation in robotics.
