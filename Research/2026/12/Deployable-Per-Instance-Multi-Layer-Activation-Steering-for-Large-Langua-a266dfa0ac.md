---
title: "Deployable Per-Instance Multi-Layer Activation Steering for Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.08829"
tags: ["激活引导", "逐实例层选择", "Persona"]
---

# Deployable Per-Instance Multi-Layer Activation Steering for Large Language Models

研究逐实例层选择与方向推断的激活引导，TKM在多数配置下接近穷举搜索，提示方向推断贡献了大部分可部署收益。

[阅读原文](https://arxiv.org/abs/2608.08829)

## 内容

arXiv:2608.08829v2 Announce Type: replace-cross
Abstract: Activation steering adds learned vectors to a frozen model's residual stream. We study per-instance layer selection, direction inference, and adaptive-K gating, where K is the number of steered layers. On two 8B models and six Persona traits, greedy selection by individual-layer effect (Top-K-Marginal, TKM) improves on the best fixed triple in most configurations and nearly matches exhaustive search. These gold-scored effects train W2S-Multi, a prompt-based ranker that is label-free at inference. At fixed K=3 under uniform dose, it recovers 93% (95% CI 90-96%) of exhaustive lift on Llama and 66% (51-78%) on Aya, averaged over the six traits on movable inputs. However, two fixed sets routed by the same direction classifier, which predicts the trait-consistent answer, match or exceed it in most gated comparisons. Direction inference thus provides much of the deployable benefit. The adaptive-K gate retains nearly all fixed-K=3 lift while using fewer layers; its fluency benefit is concentrated in one configuration. Across 135 Persona traits, the ranker beats the deployable global baseline on at least 122 traits per model. The evidence concerns answer alignment, not general behavioural fidelity.
