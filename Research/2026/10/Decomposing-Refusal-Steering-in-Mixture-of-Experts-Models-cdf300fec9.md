---
title: "Decomposing Refusal Steering in Mixture-of-Experts Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04160"
tags: ["拒绝引导", "MoE", "安全对齐"]
---

# Decomposing Refusal Steering in Mixture-of-Experts Models

将拒绝引导向量方法扩展到三个开源MoE模型，单个专家平均可复现78%效果，揭示拒绝机制在架构上分布不均。

[阅读原文](https://arxiv.org/abs/2606.04160)

## 内容

arXiv:2606.04160v3 Announce Type: replace
Abstract: Safety alignment in instruction-tuned large language models (LLMs) depends on a model's ability to reliably refuse harmful or disallowed requests. Recent work has shown that a steering vector can be applied to a dense LLM during inference to suppress refusal behavior and induce responses to harmful requests. We extend this refusal steering method to three open-source Mixture-of-Experts (MoE) LLMs to decompose and better understand how refusal mechanisms operate across MoE components. We find that steering performance is uninhibited by the complex routing patterns inherent to the MoE architecture, and that a single expert recovers 78% of the full steering effect on average when free to select its own location. However, expert-level steering only recovers 54% on average when constrained to the location used by full-layer steering, a gap that widens further under safety-related system prompts. Our results also show that refusal signals captured by these steering methods differ from those captured by expert routing behavior. Together, these results suggest that refusal behavior is distributed unevenly across the MoE LLM architecture rather than governed by a single unified mechanism.
