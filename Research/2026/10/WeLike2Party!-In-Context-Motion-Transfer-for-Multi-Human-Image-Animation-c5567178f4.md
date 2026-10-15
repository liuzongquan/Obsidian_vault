---
title: "WeLike2Party! In-Context Motion Transfer for Multi-Human Image Animation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.36937"
tags: ["WeLike2Party", "多人动画", "MotionTwin"]
---

# WeLike2Party! In-Context Motion Transfer for Multi-Human Image Animation

提出WeLike2Party多人物图像动画框架，用上下文视频条件与参考非对称RoPE保持身份-动作绑定，并发布14.4K对跨身份视频数据集MotionTwin及基准。

[阅读原文](https://arxiv.org/abs/2609.36937)

## 内容

arXiv:2609.36937v2 Announce Type: replace-cross
Abstract: Human image animation aims to transfer motion from a driving video to subjects in a reference image. Despite remarkable progress in video generation, achieving high-fidelity animation of multiple interacting subjects remains a challenge. Many existing approaches rely on explicit motion representations such as 2D skeletons or parametric body meshes and struggle to preserve identity-motion binding under inter-person occlusion. To address this limitation, we propose WeLike2Party, a multi-human animation framework built on direct in-context video conditioning without explicit pose or mesh extraction at inference. We further introduce Reference Asymmetric RoPE Conditioning to preserve fine-grained appearance details, and Identity Binding Supervision to associate each reference identity with its intended motion trajectory. To support cross-identity training, we construct MotionTwin, a large-scale synthetic dataset comprising 14.4K cross-identity video pairs with shared subject and camera motions, totaling 84.3 hours of photorealistic video. We additionally present MotionTwin-Bench, a cross-identity benchmark specifically designed to evaluate subject-level visual fidelity and identity-motion binding. Extensive experiments on MotionTwin-Bench and real-world videos demonstrate that WeLike2Party outperforms recent state-of-the-art methods in subject-level visual fidelity, identity-motion binding, and overall perceptual quality, particularly in multi-person interactions with substantial occlusion.
