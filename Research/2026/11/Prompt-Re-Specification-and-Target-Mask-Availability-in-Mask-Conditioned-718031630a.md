---
title: "Prompt Re-Specification and Target-Mask Availability in Mask-Conditioned Visual Reinforcement Learning for Moving-Platform Landing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20075"
tags: ["无人机降落", "SAM 3", "视觉强化学习"]
---

# Prompt Re-Specification and Target-Mask Availability in Mask-Conditioned Visual Reinforcement Learning for Moving-Platform Landing

测试冻结掩码策略在替换目标时能否仅靠改写SAM 3提示适应，改提示后香蕉垫着陆成功率由12.0%回升至68.4%。

[阅读原文](https://arxiv.org/abs/2611.20075)

## 内容

arXiv:2611.20075v1 Announce Type: cross
Abstract: Visual reinforcement learning (RL) policies that land a drone on a moving platform can fail when the landing pad looks different from the one used in training. Using binary target masks as the visual input removes most pixel-level appearance information while preserving the spatial representation of the target, and lets a text prompt specify the target. In simulation, we test whether a frozen (fixed-weight) mask-based DrQ-v2 policy can handle a new pad when only the prompt of its fine-tuned SAM 3 detector changes. A banana-themed pad lowered landing success from 75.6% to 12.0%, and SAM 3 rarely detected it under the original prompt. A revised prompt, chosen after testing several candidates, restored success to 68.4% with no weight updates. In a separate experiment with a policy trained on ground-truth masks, filling in masks that were missing while the pad was visible helped landing far more than the tested mask-centroid and area corrections. Tracking the pad over time supplied masks more often and also kept producing them after the pad was confirmed absent from the rendered image, but it did not establish a reliable improvement in landing success. Whether a usable mask reaches the policy at all thus appears to be an important limiting factor for this approach.
