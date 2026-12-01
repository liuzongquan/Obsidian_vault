---
title: "StablePrivacy: Zero-Shot Full-Body Video Anonymization Using Diffusion Models For Downstream Data Utility"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38312"
tags: ["视频匿名化", "扩散模型", "隐私效用"]
---

# StablePrivacy: Zero-Shot Full-Body Video Anonymization Using Diffusion Models For Downstream Data Utility

StablePrivacy零样本扩散框架做全身视频匿名化，保留姿态与场景并用记忆库维持时序一致性。

[阅读原文](https://arxiv.org/abs/2611.38312)

## 内容

arXiv:2611.38312v1 Announce Type: cross
Abstract: Existing privacy research mainly targets facial anonymization in images, overlooking identifying cues beyond the face (e.g., clothing and hair) or the challenges of video data. We propose StablePrivacy, a diffusion-based framework for full-body video anonymization that improves the privacy--utility trade-off. Built on Stable Diffusion, our method operates in a zero-shot manner without dataset-specific training. The framework preserves pose and scene context via ControlNet conditioning and latent-space inpainting, while a memory bank enforces temporal consistency across frames. We further introduce an injection module that retains task-relevant structure while removing identity cues. Experiments on video instance segmentation, action recognition, and person re-identification show that StablePrivacy attains a stronger privacy--utility trade-off than existing full-body anonymization methods, with competitive downstream performance across tasks and the clearest gains on person re-identification. Project page: https://rohit901.github.io/stable-privacy/
