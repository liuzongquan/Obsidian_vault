---
title: "Intervention-Certified Amplification: A Validity Gate for $\\sigma$-Weighted Post-Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33882"
tags: ["ICA", "SFT/RL混合", "TIR抑制"]
---

# Intervention-Certified Amplification: A Validity Gate for $\sigma$-Weighted Post-Training

诊断SFT/RL混合训练放大预训练行为的问题，提出配对干预门控ICA降低无效工具推理。

[阅读原文](https://arxiv.org/abs/2610.33882)

## 内容

arXiv:2610.33882v1 Announce Type: cross
Abstract: Hybrid post-training often mixes supervised fine-tuning (SFT) and reinforcement learning (RL), using training-side signals to set each sample's balance. Such signals characterize the anchor data and policy, but not whether the emphasized behavior helps in the target task and evaluation setting. This mismatch can reactivate and amplify pretrained behavior even after its literal form is removed from supervision. We demonstrate this with DIAA (Dual-Implicit Adversarial Amplification), a per-sample $\sigma$-weighted SFT/RL hybrid. With all literal Python fences removed from its anchor, DIAA emits unexecuted Tool-Integrated Reasoning (TIR) on $29%$ of MATH-500 prompts, three times vanilla GRPO. Paired interventions show $10.6$ percentage points of accuracy recovery when TIR is suppressed and comparable contributions from SFT imitation and $\sigma$-amplification; a student trained on a $0%$-TIR teacher anchor emits it at $45.8%$. Intervention-Certified Amplification (ICA) gates $\sigma$ with paired-rollout target evidence. Frozen and online ICA reduce TIR to $13.8%$ and $11.2%$, halve residual drag, improve accuracy from $47.5%$ to $48.7%$ and $49.3%$, and transfer to held-out GSM8K without retuning.
