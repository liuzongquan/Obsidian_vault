---
title: "ContextHands: Completing Hand Motion with Learned Context and Joint-Specific Body Kinematics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34027"
tags: ["ContextHands", "手部动作生成", "扩散模型"]
---

# ContextHands: Completing Hand Motion with Learned Context and Joint-Specific Body Kinematics

由身体动作序列与文本生成精细手部动作，OakInk2上关节误差与FHD均最低。

[阅读原文](https://arxiv.org/abs/2611.34027)

## 内容

arXiv:2611.34027v2 Announce Type: replace
Abstract: Detailed hand motion contributes to the realism and expressiveness of generated human motion. Despite advances in human motion generation, synthesizing fine hand movements remains challenging. We focus on generating accurate hand motion during object manipulation. We introduce ContextHands, a diffusion model that completes hand motion from a body-motion sequence and text descriptions assigned to hands and time intervals. ContextHands learns a probabilistic context for each hand from the descriptions and body motion through auxiliary hand prediction and joint training with the generator. The joints of each hand share this context, while each joint queries spatial and temporal body features for its own kinematic condition. A single diffusion generator combines the shared context with these joint-specific conditions to produce detailed hand motion. On the OakInk2 dataset, ContextHands achieves lower hand joint position errors and lower Fr\'echet Hand Distance than all five methods adapted to this task. In qualitative comparisons, it more closely reproduces the hand poses used for grasping and tool use. These results demonstrate the effectiveness of our architecture for precise hand-motion generation from body motion and text. We will release our code and pretrained models to support further research.
