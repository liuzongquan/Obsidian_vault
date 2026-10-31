---
title: "L3G-World: Real-Time Infinite World Generation with Latent 3D Gaussian Memory"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40614"
tags: ["L3G-World", "3D高斯记忆", "实时生成"]
---

# L3G-World: Real-Time Infinite World Generation with Latent 3D Gaussian Memory

提出L3G-World，以潜在3D高斯记忆实现实时无限世界生成，内存更新快3.2倍、渲染快359倍。

[阅读原文](https://arxiv.org/abs/2610.40614)

## 内容

arXiv:2610.40614v1 Announce Type: new
Abstract: Interactive world models generate visual content conditioned on user actions, yet maintaining spatial consistency over long-horizon exploration in real time remains challenging. Existing approaches rely on either temporal context or explicit 3D memory, both of which scale poorly because memory grows with the length of the generated stream. Moreover, explicit 3D memories condition latent video generators by re-encoding RGB renderings, which precludes real-time generation. In this paper, we introduce a Latent 3D Gaussian Memory (L3G) that combines the efficiency of feed-forward reconstruction with a compact, rapidly renderable scene representation. Building on this memory, we propose L3G-World, in which a memory updater and a video diffusion transformer (DiT) alternate autoregressively to generate spatially consistent worlds. The memory updater spawns Gaussians in newly observed regions and refines existing ones, so that the memory grows with scene extent rather than stream length. Each Gaussian further stores a VAE latent feature, allowing the memory to be rendered directly into the DiT's latent space without VAE re-encoding. Experiments show that L3G-World achieves state-of-the-art generation quality and long-horizon spatial consistency, with up to $38.6\times$ fewer 3D primitives, $3.2\times$ faster memory updates, and $359\times$ faster memory rendering relative to the most efficient prior 3D-memory baseline for each metric, enabling real-time world generation at 9 FPS.
