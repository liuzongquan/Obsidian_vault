---
title: "Composable Soft-Prompt Distillation of RL Experts: Toward Continual Post-Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27376"
tags: ["软提示蒸馏", "持续后训练", "RL专家"]
---

# Composable Soft-Prompt Distillation of RL Experts: Toward Continual Post-Training

CSPD将每个RL专家蒸馏为软提示并拼接组合，22/23设置恢复至少90%教师增益。

[阅读原文](https://arxiv.org/abs/2611.27376)

## 内容

arXiv:2611.27376v1 Announce Type: cross
Abstract: RL post-training typically produces domain experts that must then be consolidated into one model, and as new experts keep arriving, this consolidation becomes a continual process. Weight merging and multi-teacher on-policy distillation (MOPD) must re-consolidate the whole model whenever an expert is added, and can erode capabilities outside the target domains. We propose Composable Soft-Prompt Distillation (CSPD), which keeps the pre-RL model frozen, distills each RL expert independently into a soft prompt, and composes experts by concatenating their prompts without joint training. A single soft prompt suffices to distill an RL expert, recovering at least 90% of the teacher's gain in 22 of 23 math, code, and agent settings. Independently trained prompts compose well. In a multi-expert setting, the average rises with every expert added, and the full composition matches MOPD (67.83 vs. 67.79). The composition generalizes best across six held-out benchmarks. Input-space adaptation adds little serving overhead, keeping throughput within 1.5% of the unadapted backbone and reaching 2.40x that of rank-4 LoRA. These results point toward continual post-training on a fixed backbone.
