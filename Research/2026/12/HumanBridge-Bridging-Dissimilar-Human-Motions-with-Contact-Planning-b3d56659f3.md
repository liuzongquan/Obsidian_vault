---
title: "HumanBridge: Bridging Dissimilar Human Motions with Contact Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39566"
tags: ["HumanBridge", "动作过渡", "接触规划"]
---

# HumanBridge: Bridging Dissimilar Human Motions with Contact Planning

提出HumanBridge扩散框架桥接两段动作，用接触规划保持脚步模式，在LaFAN1上脚滑减少4.6倍、穿地率降至0.23%。

[阅读原文](https://arxiv.org/abs/2611.39566)

## 内容

arXiv:2611.39566v1 Announce Type: new
Abstract: Connecting two existing motions is a fundamental operation in character animation. Both clips must be played back unchanged, yet they usually come from different motions and disagree in pose, velocity, and gait phase, so no ground-truth transition exists. Inertialization keeps the boundaries smooth, but it only blends the offset between the clips, so the feet slide and sink into the floor. In-betweening and motion diffusion methods instead synthesize new motion, but they produce visible jumps at the boundaries. To address both problems, we introduce HumanBridge, a diffusion-based framework that bridges two existing motions with seamless transitions and high-quality foot motion. At the boundaries, two learned blending schedules guide each denoising step toward extrapolations of the prefix and suffix clips, which preserves velocity continuity. Within the transition, a contact planner predicts a foot contact schedule that continues the stepping pattern of the prefix clip into that of the suffix clip, and lightweight cross-attention adapters condition every transformer block on this schedule. Since no ground truth is available, we train the model through its complete sampling chain, with losses on boundary continuity, smoothness, foot skating and floor penetration. Experiments on LaFAN1 and HumanML3D show that HumanBridge is the only method that keeps both the boundaries continuous and the foot motion close to real motion. On LaFAN1, compared with inertialization, it reduces foot skating by 4.6 times and floor penetration from 13.47\% to 0.23\%, while keeping boundary discontinuities at 0.2\%. Ablation studies show that the blending schedules reduce both the jumps at the boundaries and foot skating, and that without the contact plan both feet stay off the ground in 86.0\% of the frames.
