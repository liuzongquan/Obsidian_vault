---
title: "BACAM: Behavior-Aware Continual Agent Merging for Multi-Turn Interaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04966"
tags: ["BACAM", "持续模型合并", "多轮交互"]
---

# BACAM: Behavior-Aware Continual Agent Merging for Multi-Turn Interaction

提出行为感知持续智能体合并BACAM，用专家引导的行为监督学习合并门控，四项交互任务平均成功率62.82%。

[阅读原文](https://arxiv.org/abs/2610.04966)

## 内容

arXiv:2610.04966v2 Announce Type: replace
Abstract: Model merging offers a way to integrate the capabilities of specialized experts, but existing agent merging methods typically require all of them to be available at once. We study continual agent merging, which integrates incoming experts sequentially without retaining previously merged experts. Yet merging in parameter space or feature subspaces does not ensure that the merged model acquires an incoming expert's behavior on interaction trajectories. Moreover, updates toward a new expert can disrupt the merged model's previously integrated interactive behavior. Therefore, we propose Behavior-Aware Continual Agent Merging (BACAM), which learns parameter-wise merging gates from candidate-generated trajectories using expert-guided behavioral supervision. Task-level stability-plasticity control and tensor-level conflict-aware update budgets limit interference with existing capabilities while allowing new ones to be acquired. The learned gates are folded into the model weights without additional inference-time parameters. Across four interactive tasks - web shopping, tool use, information retrieval, and embodied interaction - BACAM achieves an average success rate of 62.82%, exceeding the strongest evaluated merging baseline by 21.69 percentage points. Our code is publicly available at https://github.com/shuaitongli/BACAM.
