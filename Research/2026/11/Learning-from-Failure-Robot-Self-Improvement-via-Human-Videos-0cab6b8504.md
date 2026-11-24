---
title: "Learning from Failure: Robot Self-Improvement via Human Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.21406"
tags: ["DGAC", "机器人自我改进", "人类视频"]
---

# Learning from Failure: Robot Self-Improvement via Human Videos

提出DGAC用人类视频预训练的动力学与价值模型生成纠正动作，七项真机任务成功率从40%升至81%。

[阅读原文](https://arxiv.org/abs/2606.21406)

## 内容

arXiv:2606.21406v2 Announce Type: replace-cross
Abstract: Learning from deployment experience is essential for robots to improve their performance in the real world. A robot should be able to learn from failed executions, but these do not reveal which actions would have succeeded, and obtaining corrections from human experts requires costly monitoring and intervention. Human videos offer a rich source of interaction experience, showing how actions change the environment and lead to task completion. To turn this experience into corrective supervision, we introduce Dynamics-Guided Action Correction (DGAC), which uses dynamics and value models pretrained on human videos to construct alternative actions at failed states and evaluate their outcomes without executing each candidate. We evaluate our method on seven real-world manipulation tasks across two robot embodiments and demonstrate that it improves the average success rate from 40% to 81%, requiring no expert corrections during self-improvement. We further show that generated corrections enable recovery from failed executions and provide more effective training targets than imagined policy rollouts using the same models and data. Finally, we demonstrate that human-video dynamics and value models provide effective corrective supervision for policies pretrained on either human or robot data, suggesting that human videos benefit robot learning in addition to policy initialization.
