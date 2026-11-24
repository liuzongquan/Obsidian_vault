---
title: "Defending Vision-Language-Action Models against Transferable Attacks via Visual-Proprioceptive Consistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28346"
tags: ["VLA对抗防御", "本体感知", "机器人安全"]
---

# Defending Vision-Language-Action Models against Transferable Attacks via Visual-Proprioceptive Consistency

利用本体感知状态与视觉推断位置的一致性检测可迁移对抗攻击，并在真实机器人任务上验证防御有效。

[阅读原文](https://arxiv.org/abs/2611.28346)

## 内容

arXiv:2611.28346v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) models have demonstrated strong capabilities in a wide range of robotic tasks. However, adversarial attacks in VLA models have shown strong transferability across robotic tasks, posing significant threats to robotic systems. Despite their different attack strategies, we observe that these transferable attacks share a common consequence: they disrupt the VLA model's perception towards the robot itself. Motivated by this observation, we propose a proprioception-grounded defense framework that leverages trusted proprioceptive information to detect and mitigate transferable adversarial attacks. Specifically, we utilize the robot's proprioceptive states to establish a trusted spatial reference, and compare it with the robot's perceived location inferred from visual features. Discrepancies between these two sources provide a reliable signal for detecting adversarial attacks. Extensive experiments demonstrate effective detection of transferable adversarial patches and improved closed-loop performance. Real-robot experiments further demonstrate the effectiveness of our defense on real-world robotic tasks.
