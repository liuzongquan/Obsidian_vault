---
title: "FurnitureVLA: Learning Long-Horizon Bimanual Furniture Assembly with Vision-Language-Action Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.01212"
tags: ["FurnitureVLA", "双臂装配", "VLA"]
---

# FurnitureVLA: Learning Long-Horizon Bimanual Furniture Assembly with Vision-Language-Action Model

提出FurnitureVLA进度增强VLA，将双臂家具装配仿真成功率从48%提升至80%。

[阅读原文](https://arxiv.org/abs/2607.01212)

## 内容

arXiv:2607.01212v2 Announce Type: replace-cross
Abstract: Current work on robot furniture assembly mostly focuses on toy-scale settings or single-arm manipulation. We introduce FurnitureVLA, the first systematic study of real-scale bimanual furniture assembly using Vision-Language-Action models (VLAs). We formalize the task, develop a simulation pipeline for expert data generation and evaluation, and build a VR teleoperation system for single-operator collection of high-quality real-world bimanual demonstrations. To address extreme long-horizon assembly with up to 7 subtasks and 1550 control steps, we propose a progress-enhanced VLA, finetuned on semantically grounded subtasks, that jointly predicts actions and a continuous progress signal, enabling automatic subtask transitions and reducing compounding errors. Across three furniture types, FurnitureVLA raises average simulation success from 48% for monolithically finetuned $\pi\_{0.5}$ to 80%, comparable to oracle baselines. We then ask what improves assembly success and what bounds it: perception and control design choices account for a 22% relative gain, while physical execution, not coordination, is the main limit, with 65% success at half the alignment tolerance. On a real Kinova Gen3 platform, the hardest IVAR chair drops only 16% in absolute success from simulation, while finetuned $\pi\_{0.5}$ reaches 0%, and simulation co-training raises success on the LACK side table from 73% to 93%.
