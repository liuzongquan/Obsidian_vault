---
title: "Dexterous Point Policy: Learning Point-based Dexterous Hand Policies from Human Demonstrations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.10614"
tags: ["Dexterous Point Policy", "3D关键点", "人类视频迁移"]
---

# Dexterous Point Policy: Learning Point-based Dexterous Hand Policies from Human Demonstrations

提出Dexterous Point Policy，用3D关键点统一人类与机器人表征，无需机器人演示即从人类视频学习灵巧手策略，成功率75%。

[阅读原文](https://arxiv.org/abs/2606.10614)

## 内容

arXiv:2606.10614v2 Announce Type: replace-cross
Abstract: Robotic foundation models pre-trained on human demonstration videos have shown promise, but a significant embodiment gap remains when the resulting policies are deployed on real robots. A common remedy is to fine-tune these models on robot-specific demonstrations. However, robot data collection can be prohibitively expensive and time-consuming, which is particularly acute in dexterous manipulation, e.g., teleoperating a multi-fingered hand for even a single atomic task can take days. To address this, we introduce Dexterous Point Policy, a framework that learns dexterous manipulation policies directly from human videos and requires no robot demonstrations. Our core insight is that a unified 3D keypoint representation can bridge human and robot embodiments when used for both observations and actions. Specifically, we extract 3D keypoints of task-relevant objects and human hands from raw videos, and train an autoregressive transformer over these keypoints. We observe that at the keypoint level, specifically the wrist and fingertips, human and robot behaviors closely align, enabling direct policy transfer. On a suite of real-robot tasks spanning pick-and-place and tool use, Dexterous Point Policy attains 75.0% success, whereas a state-of-the-art VLA baseline reaches only 1.0%. Furthermore, our method generalizes strongly to unseen scenarios, including multi-object environments and novel object categories.
