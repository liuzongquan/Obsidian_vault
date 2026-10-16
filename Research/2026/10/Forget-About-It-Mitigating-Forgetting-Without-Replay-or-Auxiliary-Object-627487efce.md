---
title: "Forget About It: Mitigating Forgetting Without Replay or Auxiliary Objectives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2501.05559"
tags: ["持续学习", "灾难性遗忘", "参数插值"]
---

# Forget About It: Mitigating Forgetting Without Replay or Auxiliary Objectives

提出SFA与Lookahead的免回放微调插值方法，在Qwen3-14B持续学习上以更少训练时间取得优于回放与自适应合并的最终准确率。

[阅读原文](https://arxiv.org/abs/2501.05559)

## 内容

arXiv:2501.05559v2 Announce Type: replace-cross
Abstract: Have we made mitigating catastrophic forgetting more complicated than it needs to be? Continual adaptation often degrades performance on earlier tasks, motivating rehearsal buffers, auxiliary objectives, and adaptive merging procedures. We investigate how far a simpler alternative-periodic parameter interpolation during fine-tuning-can go on its own. We introduce Sequential Fine-tuning with Averaging (SFA) and evaluate it alongside replay-free Lookahead, originally designed for optimization stability to find compelling results. In Qwen3-14B adapter continual learning, fixed configurations of both methods outperform the tested replay and adaptive-merging configurations in mean final accuracy using up to 36.3% less task training time. Furthermore, across language and vision tasks, our results compete with more complex continual-learning methods. Together, these findings suggest that simple in-training interpolation deserves consideration before introducing more elaborate forgetting-mitigation mechanisms.
