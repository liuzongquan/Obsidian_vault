---
title: "Refining Compositional Diffusion for Reliable Long-Horizon Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.03075"
tags: ["RCD", "组合扩散", "长程规划"]
---

# Refining Compositional Diffusion for Reliable Long-Horizon Planning

提出免训练引导方法RCD，用扩散模型自重建误差和重叠一致性项缓解模式平均，在OGBench长程任务持续优于现有方法。

[阅读原文](https://arxiv.org/abs/2605.03075)

## 内容

arXiv:2605.03075v2 Announce Type: replace-cross
Abstract: Compositional diffusion planning generates long-horizon trajectories by stitching together overlapping short-horizon segments through score composition. However, when local plan distributions are multimodal, existing compositional methods suffer from mode-averaging, where averaging incompatible local modes leads to plans that are neither locally feasible nor globally coherent. We propose Refining Compositional Diffusion (RCD), a training-free guidance method that steers compositional sampling toward high-density, globally coherent plans. RCD leverages the self-reconstruction error of a pretrained diffusion model as a proxy for the log-density of composed plans, combined with an overlap consistency term that enforces consistency at segment boundaries. We show that the combined guidance concentrates sampling on high-density plans that mitigate mode-averaging. Experiments on challenging long-horizon tasks from OGBench, including locomotion, object manipulation, and pixel-based observations, demonstrate that RCD consistently outperforms existing methods.
