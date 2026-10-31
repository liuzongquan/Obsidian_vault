---
title: "Wiring Beats Blending: Structure-Aware Compensation for Transformer Downscaling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.02829"
tags: ["模型降规模", "Pythia", "最小二乘补偿"]
---

# Wiring Beats Blending: Structure-Aware Compensation for Transformer Downscaling

端到端刻画1.4B到410M转换，提出补偿与重标定的放置规则，等预算困惑度显著低于从零训练。

[阅读原文](https://arxiv.org/abs/2608.02829)

## 内容

arXiv:2608.02829v5 Announce Type: replace-cross
Abstract: Model families are trained size by size. Can a pretrained large model instead be converted into a smaller sibling? We characterize the 1.4B->410M conversion in Pythia end to end. Representations align strongly across sizes (ridge R^2=0.84); parameters align weakly. Dense weight projection is destructive; a bit-exact control places the fault in basis mixing, which breaks rotary, per-head, GELU, and LayerNorm structure. Residuals after the best-fit linear operator carry no learnable or transferable signal under shuffle controls, so conversion value lives in initialization. Matched-budget continued pre-training separates two independent levers, least-squares compensation (function lever, best zero-shot) and variance-preserving rescale (dynamics lever, best endpoints), with a placement rule read off the architecture: compensation is well-posed exactly where no normalization sits between cut and read; norm-fronted paths take rescale. At 30M tokens compensation beats the best subcloning variant on a width-reduced pair (84.6+-2.1 vs. 90.7+-3.8, 6/6 seeds) and a held-out depth-reduced pair (109.3 vs. 117.9, 3/3 seeds); the two reach parity at 33x the budget, and at ~5x the donor scale the levers anti-synergize. A second family, Qwen3-1.7B->0.6B (RMSNorm, SwiGLU, grouped-query attention), takes the placement rule unchanged but reverses a 2x2 crossing the re-fit with the activation statistic it reads: on Pythia the re-fit carries the gain and the statistic adds 2.3 perplexity; on Qwen3, with far more heterogeneous MLP unit energies, the statistic carries 66 points and the re-fit is a null on top. Informed selection + compensation + rescale is the best arm in both families, 19x and 23x lower perplexity than from scratch at matched budget (2.94 and 3.13 nats), and beats structured pruning plus distillation. Code, checkpoints, and the frozen eval corpus are released.
