---
title: "Causal Diffusion for Extreme Super-Resolution in Interactive Games"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26963"
tags: ["CIDER", "游戏超分", "因果扩散"]
---

# Causal Diffusion for Extreme Super-Resolution in Interactive Games

提出因果扩散框架从120p输入做8倍超分至960p，约13FPS，支持交互式游戏场景。

[阅读原文](https://arxiv.org/abs/2611.26963)

## 内容

arXiv:2611.26963v1 Announce Type: new
Abstract: Existing game super-resolution methods typically operate at moderate upscaling factors, struggling to recover fine visual details from extremely low-resolution inputs (e.g., 120p). At such resolutions, super-resolution shifts from reconstructing existing information toward synthesizing missing visual details. While video diffusion models offer powerful generative priors for this challenging task, their dependence on future frames limits their applicability to interactive games. We present CIDER, a causal diffusion framework for extreme game super-resolution that synthesizes high-frequency details from current and past low-resolution frames, guided by G-buffers (depth and motion vectors) to preserve scene structure and temporal consistency. We collect data from two AAA games (Cyberpunk 2077 and Black Myth: Wukong). To reduce inference load, we develop a lightweight latent projection encoder tailored to ultra-low-resolution inputs, fine-tune a decoder (TAE) on our high-resolution outputs, and distill the diffusion model to reach interactive frame rates. Our experiments demonstrate high-fidelity 8$\times$ upscaling from 120p to 960p at around 13 FPS, outperforming state-of-the-art game upscalers in visual quality and showing potential for 16$\times$ magnification.
