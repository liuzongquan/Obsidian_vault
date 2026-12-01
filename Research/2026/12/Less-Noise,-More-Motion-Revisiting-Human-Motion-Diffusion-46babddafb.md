---
title: "Less Noise, More Motion: Revisiting Human Motion Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38246"
tags: ["人类运动扩散", "clean motion", "抖动减半"]
---

# Less Noise, More Motion: Revisiting Human Motion Diffusion

系统研究运动表示与预测目标组合，发现原始关节数据下预测干净运动可降FID 40%且抖动减半。

[阅读原文](https://arxiv.org/abs/2611.38246)

## 内容

arXiv:2611.38246v1 Announce Type: new
Abstract: Diffusion and flow matching human motion models require three coupled design choices: the motion representation (raw joint positions, engineered redundant features, or autoencoder latents), the prediction target (velocity, noise, or clean motion), and the loss space. Current works inherit their prediction targets and loss objectives from image generation or set them for convenience and rely on redundant or latent representations, which can help hide unwanted generative noise at the cost of error-prone processing, lossy reconstruction, and challenges in applying spatial control. Raw joint positions are a simpler representation, but we observe that standard velocity and noise prediction models operating on them produce motion jitter and bone-length fluctuations that metrics such as FID fail to capture. We conduct a systematic study on this design space and train a flow-matching Transformer with all nine prediction-loss combinations on the HumanML3D and KIT-ML datasets. We find that clean motion prediction is key to producing high-quality predictions for diffusion models trained on raw joint position data. This matches the FID of velocity prediction with half the Jerk (a proxy for jitter), converges in half the training iterations, and performs well even at 5M parameters. When combined with a logit-normal timestep sampler and simple Euler solver, it lowers HumanML3D FID by 40% over prior raw-motion diffusion methods at three to four times fewer network evaluations. This advantage vanishes when applied to autoencoder latent motion features, which supports our hypothesis that the relative advantage of clean motion prediction stems from the intrinsic low-dimensional nature of plausible human motion data. https://setarehc.github.io/LessNoiseMoreMotion/
