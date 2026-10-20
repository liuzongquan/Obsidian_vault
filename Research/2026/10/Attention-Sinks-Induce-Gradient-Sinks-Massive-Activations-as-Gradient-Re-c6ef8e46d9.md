---
title: "Attention Sinks Induce Gradient Sinks: Massive Activations as Gradient Regulators in Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.17771"
tags: ["注意力汇", "梯度汇", "巨型激活"]
---

# Attention Sinks Induce Gradient Sinks: Massive Activations as Gradient Regulators in Transformers

发现注意力汇可诱导梯度汇，提出巨型激活是RMSNorm介导的梯度调节机制，并用V-scale验证。

[阅读原文](https://arxiv.org/abs/2603.17771)

## 内容

arXiv:2603.17771v3 Announce Type: replace-cross
Abstract: Attention sinks and massive activations are recurring and closely related phenomena in Transformer models. Existing explanations have largely focused on the forward pass, yet in pre-norm Transformers, large residual-stream norms play only an indirect forward role because sublayers operate on normalized inputs. We study this relationship from the perspective of backpropagation. Empirically and theoretically, we show that under causal masking, attention sinks can induce pronounced gradient concentration, which we term gradient sinks. Since the RMSNorm Jacobian attenuates gradients roughly in inverse proportion to input norm, massive activations can be understood as adaptive regulators of this localized gradient pressure during training. This interpretation predicts that attenuating sink-induced gradients should weaken massive activations. We test this prediction with V-scale, a modification that adjusts backpropagated gradients on the value paths. In V-scale models and a backward-only control, attention sinks are preserved, whereas massive activations are suppressed. These results identify gradient sinks as a backward-pass counterpart of attention sinks, and massive activations as an adaptive RMSNorm-mediated response that attenuates the resulting localized training pressure. Our code is available at https://github.com/LARS-research/GradientSink.
