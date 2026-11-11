---
title: "Learning Dexterous Manipulation Using Contact Wrench Guidance From Human Demonstration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.00033"
tags: ["CHORD", "灵巧操作", "接触力旋量"]
---

# Learning Dexterous Manipulation Using Contact Wrench Guidance From Human Demonstration

提出CHORD，以物体接触力旋量空间引导强化学习，4739个双手灵巧操作任务平均成功率82.12%。

[阅读原文](https://arxiv.org/abs/2607.00033)

## 内容

arXiv:2607.00033v3 Announce Type: replace-cross
Abstract: Dexterous robot manipulation can benefit from the abundance of human demonstrations, but transferring such demonstrations to robot policies remains challenging. We present Contact Wrench Guidance from Human Demonstration in Robotic Dexterous Manipulation (CHORD), a framework for long-horizon manipulation of rigid and articulated objects with reinforcement learning. The key idea is object-centric contact wrench space guidance: we represent human and robot motions by the forces and torques they can induce on the object, enabling similarity to be measured by the induced instantaneous motions. This guidance makes reinforcement learning more scalable for contact-rich dexterous manipulation. We further introduce a large-scale simulation benchmark with 4,739 bimanual dexterous manipulation tasks, constructed from motion-capture datasets and reconstructed in-house videos. Evaluated on 1,831 benchmark tasks, CHORD achieves an average success rate of 82.12%, demonstrating strong scalability. CHORD also generalizes to whole-body manipulation from hand-only and third-person demonstrations, achieving a 90.77% success rate, and the learned policies transfer to the real world in both open-loop and closed-loop settings.
