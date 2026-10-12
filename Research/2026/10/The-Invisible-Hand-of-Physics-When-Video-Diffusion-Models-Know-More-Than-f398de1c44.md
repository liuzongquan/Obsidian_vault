---
title: "The Invisible Hand of Physics: When Video Diffusion Models Know More Than They Show"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.05328"
tags: ["视频扩散", "物理合理性", "探针分析"]
---

# The Invisible Hand of Physics: When Video Diffusion Models Know More Than They Show

通过逆向采样探测视频扩散模型，发现物理合理性可从去噪Transformer状态线性解码，平均准确率约81.27%。

[阅读原文](https://arxiv.org/abs/2606.05328)

## 内容

arXiv:2606.05328v2 Announce Type: replace-cross
Abstract: Modern video diffusion models generate increasingly realistic and temporally coherent videos, motivating their use as candidate world simulators. Yet it remains unclear whether these models internally encode physical structure, or merely reproduce motion patterns seen during training. We study this question by probing video diffusion models along latent trajectories corresponding to real videos with known physical plausibility. To obtain such trajectories, we approximately invert the deterministic sampling process by integrating the learned velocity field backward from a clean video latent to noise, giving access to the model's intermediate states and attention maps. Using these recovered trajectories, we show that physical plausibility is linearly decodable from diffusion transformer states across IntPhys and InfLevel, reaching around 81.27% average accuracy and outperforming dedicated representation-learning baselines such as V-JEPA and VideoMAE. Surprisingly, this signal is absent from the VAE latent input and emerges inside the denoising transformer itself, despite the model not being trained with a self-supervised predictive objective. These findings suggest that physically meaningful representations can arise as a byproduct of generative denoising.
