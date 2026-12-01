---
title: "Does Representation Matching Make Refusal Harder to Ablate? A Controlled Study of Iterated Linear Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38228"
tags: ["拒答消融", "表征匹配", "线性攻击"]
---

# Does Representation Matching Make Refusal Harder to Ablate? A Controlled Study of Iterated Linear Attacks

控制研究表征匹配对拒绝方向消融的影响，发现效果依赖模型与提取协议。

[阅读原文](https://arxiv.org/abs/2611.38228)

## 内容

arXiv:2611.38228v1 Announce Type: new
Abstract: Projecting a direction from the residual stream can suppress refusal in instruction-tuned language models. We ask whether representation matching during fine-tuning delays suppression while keeping refusal on harmless prompts low. We vary mean matching, covariance matching, distillation, and token pooling, and compare with Refusal Feature Adversarial Training (ReFAT). Under an iterated protocol excluding the final 20% of source layers, the first observed rank at which the pointwise 95% Wilson upper bound for harmful-prompt refusal fell below 30% was $K=4$ for the untouched Llama checkpoint and $K=11$ for mean matching with knowledge distillation (KD), selected on development data. These crossings describe one checkpoint per condition. Clean MMLU, GSM8K, and HellaSwag scores were similar or higher for Mean + KD. With all source layers, Mean + KD first crossed at $K=3$ and the untouched checkpoint had no observed crossing through $K=20$. Under an adaptive rank-4 projection, the interval for Mean + KD lay below 30% and the untouched checkpoint's interval included 30%. Covariance matching was unnecessary for the restricted-protocol result, and some conditions without KD frequently refused harmless prompts. In an aligned factorial comparison of refusal-feature ablation training (RFA) and KD, no cell met all behavioral and capability criteria under either GSM8K scoring rule. RFA alone met the capability criterion only with flexible answer extraction. RFA+KD met the behavioral criteria and lost 3.68 MMLU points relative to the source checkpoint, with an observed interaction of $-3.59$ points. On the tested Qwen2.5-1.5B checkpoint, Mean + KD first crossed at $K=1$ versus $K=2$ for untouched Qwen. The observed effect of representation matching on refusal depends on the model and extraction protocol.
