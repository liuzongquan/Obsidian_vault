---
title: "Recovering LoRA Adapter Weights from Log-Probabilities"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00549"
tags: ["LoRA恢复", "对数概率", "模型安全"]
---

# Recovering LoRA Adapter Weights from Log-Probabilities

仅用下一词对数概率和公开基座即可恢复LoRA适配器参数，在GPT-2与Llama上验证。

[阅读原文](https://arxiv.org/abs/2612.00549)

## 内容

arXiv:2612.00549v1 Announce Type: cross
Abstract: Fine-tuning a public base model with a low-rank adapter is the standard way to build a deployed language model, and the adapter is then the only proprietary part of the deployment. We show that it can be recovered at the parameter level, not merely imitated, from the next-token log-probabilities a standard inference interface returns, using nothing but prompts of ordinary tokens and the public base. The attack rests on prompts so short that each attention head has a single free weight, which turns every response into linear equations in the adapter. On GPT-2 small with rank-one adapters trained on text, five thousand prompts recover every layer's query and value increments to a relative error of 10^-8, and the clones are indistinguishable from their victims to double-precision rounding. The same procedure recovers rank-four and rank-eight adapters and carries over to Llama-3.2-1B. The number of prompts needed is bounded below by the model dimension, and the bound is tight. Returning only the 20 or 5 largest log-probabilities does not prevent recovery once longer prompts are used. What binds is the victim's arithmetic: under bf16 the recovered parameters stay 10-20% from the truth, yet the clone behaves within ten percent of the victim's own redeployment noise, on a real serving stack as in simulation. The protection an interface offers is set by its precision, truncation and noise, not by the size of the increment.
