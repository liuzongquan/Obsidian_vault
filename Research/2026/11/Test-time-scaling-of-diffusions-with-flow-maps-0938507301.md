---
title: "Test-time scaling of diffusions with flow maps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.22688"
tags: ["扩散模型", "Flow Map", "测试时缩放"]
---

# Test-time scaling of diffusions with flow maps

提出FMTT，用流映射在测试时引导扩散采样以提升奖励，优于基于奖励梯度的方法。

[阅读原文](https://arxiv.org/abs/2511.22688)

## 内容

arXiv:2511.22688v2 Announce Type: replace-cross
Abstract: A common recipe to improve diffusion models at test-time so that samples score highly against a user-specified reward is to introduce the gradient of the reward into the dynamics of the diffusion itself. This procedure is often ill posed, as user-specified rewards are usually only well defined on the data distribution at the end of generation. While common workarounds to this problem are to use a denoiser to estimate what a sample would have been at the end of generation, we propose a simple solution to this problem by working directly with a flow map. By exploiting a relationship between the flow map and velocity field governing the instantaneous transport, we construct an algorithm, Flow Map Trajectory Tilting (FMTT), which provably performs better ascent on the reward than standard test-time methods involving the gradient of the reward. The approach can be used to either perform exact sampling via importance weighting or principled search that identifies local maximizers of the reward-tilted distribution. We demonstrate the efficacy of our approach against other look-ahead techniques, and show how the flow map enables engagement with complicated reward functions that make possible new forms of image editing, e.g. by interfacing with vision language models.
