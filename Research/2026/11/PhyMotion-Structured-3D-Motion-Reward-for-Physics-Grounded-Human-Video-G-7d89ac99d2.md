---
title: "PhyMotion: Structured 3D Motion Reward for Physics-Grounded Human Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14269"
tags: ["PhyMotion", "3D运动奖励", "视频生成"]
---

# PhyMotion: Structured 3D Motion Reward for Physics-Grounded Human Video Generation

提出PhyMotion将生成视频恢复为3D人体轨迹并在MuJoCo评估物理可行性，作为奖励使盲评获68 Elo提升。

[阅读原文](https://arxiv.org/abs/2605.14269)

## 内容

arXiv:2605.14269v2 Announce Type: replace-cross
Abstract: Generating realistic human motion is a central yet unsolved challenge in video generation. While reinforcement learning (RL)-based post-training has driven recent gains in general video quality, extending it to human motion remains bottlenecked by a reward signal that cannot reliably score motion realism. Existing video rewards primarily rely on 2D perceptual signals, without explicitly modeling the 3D body state, contact, and dynamics underlying articulated human motion, and often assign high scores to videos with floating bodies or physically implausible movements. To address this, we propose PhyMotion, a structured, fine-grained motion reward that grounds recovered 3D human trajectories in a physics simulator and evaluates motion quality along multiple dimensions of physical feasibility. Concretely, we recover SMPL body meshes from generated videos, retarget them onto a humanoid in the MuJoCo physics simulator, and evaluate the resulting motion along three axes: kinematic plausibility, contact and balance consistency, and dynamic feasibility. Each component provides a continuous and interpretable signal tied to a specific aspect of motion quality, allowing the reward to capture which aspects of motion are physically correct or violated. Experiments show that PhyMotion achieves stronger correlation with human judgments than existing reward formulations. These gains carry over to RL-based post-training, where optimizing PhyMotion leads to larger and more consistent improvements than optimizing existing rewards, improving motion realism across both autoregressive and bidirectional video generators under both automatic metrics and blind human evaluation (+68 Elo gain). Ablations show that the three axes provide complementary supervision signals, while the reward preserves overall video generation quality with only modest training overhead.
