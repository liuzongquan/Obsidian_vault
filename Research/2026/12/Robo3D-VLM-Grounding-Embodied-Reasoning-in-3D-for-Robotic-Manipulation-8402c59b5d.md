---
title: "Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38702"
tags: ["Robo3D-VLM", "3D具身推理", "机器人操作"]
---

# Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation

提出7B模型Robo3D-VLM，将具身推理链统一到3D点，构建Robo3D-3M与Robo3D-Bench，真机任务成功率88.0%。

[阅读原文](https://arxiv.org/abs/2611.38702)

## 内容

arXiv:2611.38702v1 Announce Type: cross
Abstract: Generalizable robotic manipulation requires embodied reasoning: understanding the scene, identifying what to manipulate, where to make contact, where to place it, and how it should move. However, existing vision-language models (VLMs) either reason in the image plane or address only isolated 3D capabilities, leaving a pixel-to-space gap between reasoning and physical execution. We propose Robo3D-VLM, a 7B VLM that grounds the full chain of embodied reasoning in 3D. It perceives metric geometry by fusing pixel-aligned point maps into its visual tokens and expresses every step as 3D points. Robo3D-VLM first acquires 3D spatial understanding via supervised fine-tuning (SFT), then extends it to the full chain via reinforcement fine-tuning (RFT) with rewards computed in 3D. To support training and evaluation, we construct Robo3D-3M, a large-scale dataset for 3D embodied reasoning, and Robo3D-Bench, a benchmark verifying it directly in 3D. Robo3D-VLM achieves the best overall performance across six spatial reasoning benchmarks and on Robo3D-Bench, and reaches 88.4% and 78.2% success rates on SimplerEnv WidowX and Google Robot and 88.0% across five real-world Franka tasks without any robot-specific action training, a 38.0-point improvement over the strongest baseline. It further handles long-horizon and contact-rich tasks with high-level planners and low-level controllers.
