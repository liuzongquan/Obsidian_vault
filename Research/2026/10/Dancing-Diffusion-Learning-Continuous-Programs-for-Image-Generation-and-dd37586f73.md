---
title: "Dancing Diffusion: Learning Continuous Programs for Image Generation and Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28003"
tags: ["DancingDiff", "扩散编辑", "条件编程"]
---

# Dancing Diffusion: Learning Continuous Programs for Image Generation and Editing

将扩散条件拆为按时间步的连续条件块形成潜在程序，支持复用已执行前缀并保留内容的编辑。

[阅读原文](https://arxiv.org/abs/2610.28003)

## 内容

arXiv:2610.28003v1 Announce Type: new
Abstract: Diffusion models generate samples through a multi-step denoising trajectory, yet condition every step on the same instruction, so the trajectory cannot be addressed at the level of individual operations. We introduce Dancing Diffusion, which assigns each span of timesteps a dedicated continuous condition block and thereby turns conditioning into a latent program. A compiler maps text features into this program, and a fixed pretrained generator executes its blocks over successive sampling intervals. The trajectory can then dance, keeping its executed history while its continuation is redirected. A shared prefix is executed once and reused, and a later operation is rewritten while content fixed by earlier operations is preserved. The compiler is trained through the images it produces, with visual feedback on both the requested change and the retained content. On SANA, reusing an executed prefix preserves markedly more of the scene than regenerating from noise at a similar strength of edit, learned conditions preserve more background than native prompt switching from the same saved state, and the learned program improves generation quality over native SANA. Later branches weaken the edit, which leaves semantic control over individual operations limited. By converting a single-instruction trajectory into a program of addressable operations, Dancing Diffusion lays a foundation for structured intermediate computation in diffusion models.
