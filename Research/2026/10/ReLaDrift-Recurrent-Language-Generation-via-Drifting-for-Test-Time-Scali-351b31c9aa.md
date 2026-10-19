---
title: "ReLaDrift: Recurrent Language Generation via Drifting for Test-Time Scaling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23225"
tags: ["ReLaDrift", "漂移模型", "测试时扩展"]
---

# ReLaDrift: Recurrent Language Generation via Drifting for Test-Time Scaling

论文提出ReLaDrift，用共享漂移模型在潜空间迭代精炼文本。

[阅读原文](https://arxiv.org/abs/2610.23225)

## 内容

arXiv:2610.23225v1 Announce Type: new
Abstract: Drifting Models generate a sample with a single function evaluation, making them attractive for fast parallel language generation, but their one-step formulation does not support iterative refinement. We propose Recurrent Language Generation via Drifting (ReLaDrift), which uses a shared Drifting Model to generate an initial draft from noise and iteratively refine it in a continuous latent space. We train this recurrence by sampling the number of rounds and applying the drifting loss only at the final round, stopping gradients through preceding rounds so that only one round requires backpropagation. Unlike the one-step Drifting Model, whose accuracy does not improve when iterated, ReLaDrift enables a trade-off between test-time computation and generation quality, as diffusion and flow language models do. On Sudoku Hard and GSM8K, it achieves competitive or superior performance compared with these iterative-generation approaches across a range of inference budgets. Our code is available at https://github.com/Yuki-Ots/ReLaDrift
