---
title: "SCALER: Breaking the Latent Scaling Bottleneck via Single-Pass Context-Anchored Latent Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.12163"
tags: ["SCALER", "潜在视觉推理", "ALPO"]
---

# SCALER: Breaking the Latent Scaling Bottleneck via Single-Pass Context-Anchored Latent Visual Reasoning

指出潜在视觉推理的缩放瓶颈，提出单次前向上下文锚定的辅助token生成方法，在MME-RealWorld-Lite达57.84%。

[阅读原文](https://arxiv.org/abs/2605.12163)

## 内容

arXiv:2605.12163v3 Announce Type: replace
Abstract: Longer chains of thought substantially improve language reasoning on complex problems, inspiring efforts to scale visual reasoning via continuous latents. However, evaluating visual latent reasoning across complexity and sequence length reveals a fundamental \*\*Latent Scaling Bottleneck\*\*: existing methods yield modest gains only within short budgets ($\leq 30$ tokens) on simple tasks, yet stagnate or \*degrade\* on harder tasks and longer chains. Controlled diagnostics trace this bottleneck to two root causes. First, \*\*Latent Representation Saturation\*\* under autoregressive conditioning causes step-wise cosine novelty to decay exponentially and saturate after $\sim 30$ steps. Second, \*\*Over-Compressed Supervision Targets\*\* from heavily pooled ($\geq 128\times$) image embeddings lose fine-grained spatial structure and act like meaningless padding. We propose \*\*SCALER\*\* (\*\*S\*\*ingle-Pass \*\*C\*\*ontext-\*\*A\*\*nchored \*\*L\*\*at\*\*e\*\*nt Visual \*\*R\*\*easoning), whose lightweight \*detransformer\* synthesizes spatially aligned auxiliary tokens from full-sequence hidden states \*in a single forward pass\*, anchoring each token to the original visual space. Coupled with three-stage SFT and \*\*ALPO\*\* (\*\*A\*\*uxiliary \*\*L\*\*atent \*\*P\*\*olicy \*\*O\*\*ptimization) for differentiable RL, SCALER extends effective latent length by over $30\times$, achieves state-of-the-art open-source accuracy (e.g., \*\*57.84%\*\* on MME-RealWorld-Lite, +12.09% over backbone, +10.47% over GPT-6-luna), with strong OOD generalization. Our project page: [https://bonjour-codedev.github.io/SCALER/](https://bonjour-codedev.github.io/SCALER/).
