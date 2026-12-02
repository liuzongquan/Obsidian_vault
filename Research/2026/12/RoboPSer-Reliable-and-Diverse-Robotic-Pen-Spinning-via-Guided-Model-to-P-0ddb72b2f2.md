---
title: "RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41908"
tags: ["转笔", "灵巧操作", "仿真到真机"]
---

# RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement

提出三阶段模型到策略精炼框架，十个转笔任务真机平均成功率从0提升到98%。

[阅读原文](https://arxiv.org/abs/2611.41908)

## 内容

arXiv:2611.41908v2 Announce Type: replace-cross
Abstract: Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting. The framework uses real-world experience to improve both the training simulator and the deployed controller. Offline human guidance and coarse-physics-guided analysis identify targeted corrections, which we optimize through physical trials to establish initial success. The resulting trajectories support learning a hybrid simulator with shared per-contact neural compensation, reducing contact-model mismatch and enabling policy refinement in simulation. The refined controller provides a stronger high-frequency feedback base, while its rollouts define a structured action representation for learning coordinated residual sequences through real-world reinforcement learning. This enables direct real-world optimization without further dynamics-model refinement. Across six dynamic and four slower tasks on two hand embodiments, mean success rises from 0% to 98% over 50 trials per task (all $\geq 90\%$, nine $\geq 96\%$, six 100%). Sustained rotation exceeds 20 minutes on selected tasks and 30 minutes ($268\pi$ radians) beyond pen spinning. Selected policies partially generalize zero-shot to new objects; 250-500 additional real-world rollouts yield 96-100% success on seven variants and 16+ minutes of continuous rotation on an eighth. These results suggest a practical sim-to-real path from zero success under direct transfer to reliable real-world execution of challenging, dynamic, contact-sensitive dexterous skills.
