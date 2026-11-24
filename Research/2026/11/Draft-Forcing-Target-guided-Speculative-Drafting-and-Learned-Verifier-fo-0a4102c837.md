---
title: "Draft Forcing: Target-guided Speculative Drafting and Learned Verifier for Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30328"
tags: ["DraftForcing", "视频扩散", "1.63倍加速"]
---

# Draft Forcing: Target-guided Speculative Drafting and Learned Verifier for Autoregressive Video Generation

提出Draft Forcing，用目标引导草稿与学习验证器加速自回归视频生成，DiT最高1.63倍加速。

[阅读原文](https://arxiv.org/abs/2611.30328)

## 内容

arXiv:2611.30328v1 Announce Type: new
Abstract: Autoregressive video diffusion models enable streaming synthesis chunk by chunk, yet invoking the large model for every chunk remains costly. While chunk-level speculative decoding can offload chunks to a lightweight draft model, existing approaches suffer from two limitations: (1) an off-the-shelf draft diverges from the target's trajectory, compounding errors in history; and (2) they either omit verification or rely on costly post-decode aesthetic scores rather than verifying consistency against the target. We address both with Draft Forcing, a framework coupling target-guided drafting with an on-policy trained verifier. Specifically, to align the draft for high acceptance, we opt for feature-level drafting, conditioning it on multi-layer target hidden states persisted from committed chunks, whose outputs are pushed to match target trajectories with multi-aspect losses. For verification, we propose an on-policy trained feature-space verifier predicting CDF-calibrated frame-wise relative RMSE against the target. It is trained on speculative rollouts as contexts anneal from random to inference-aligned mixtures, and gates proposals without VAE decoding. On the 14B Self-Forcing target, Draft Forcing achieves $1.63\times$ DiT and $1.57\times$ end-to-end speedups on VBench with minimal quality loss, and up to $1.93\times$ DiT ($1.82\times$ end-to-end) when combined with orthogonal KV compression. It generalizes to accelerate a streaming variant of MiniMax-H3, generating over $50\%$ draft frames with competitive quality.
