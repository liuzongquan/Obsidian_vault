---
title: "SarcasmReasoner: An LLM Post-Training Framework for Multimodal Sarcasm Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.05275"
tags: ["SarcasmReasoner", "多模态讽刺", "GRPO"]
---

# SarcasmReasoner: An LLM Post-Training Framework for Multimodal Sarcasm Reasoning

论文提出三阶段强化学习后训练框架SarcasmReasoner，在MUStARD++与MCSD上宏F1达72.13%与77.09%，分别提升17.49与24.89个百分点。

[阅读原文](https://arxiv.org/abs/2603.05275)

## 内容

arXiv:2603.05275v2 Announce Type: replace-cross
Abstract: Multimodal sarcasm detection requires identifying subtle incongruities across textual, acoustic, and visual cues, and remains difficult for current systems. Although multimodal large language models (MLLMs) show potential in modeling emotion and intent, zero-shot evaluations on English (MUStARD++) and Chinese (MCSD) datasets show limitations in sarcasm detection. To address this issue, we propose SarcasmReasoner, a three-stage reinforcement learning-based post-training framework that reformulates sarcasm detection as evidence-grounded reasoning. In Stage 1, a large omni-modal teacher generates diverse reasoning trajectories through stochastic sampling. In Stage 2, dual-track distillation uses correctly classified, structurally valid trajectories to initialize a smaller student through supervised fine-tuning (SFT), while both correct and incorrect trajectories are scored by modality-specific judges to train a generative reward model (GenRM) for evidence grounding. In Stage 3, Group Relative Policy Optimization (GRPO) combines prediction accuracy, format validity, and GenRM-based grounding rewards. SarcasmReasoner achieves 72.13% Macro-F1 on MUStARD++ and 77.09% on MCSD. These scores are 17.49 and 24.89 percentage points higher than those of its zero-shot Qwen2.5-Omni-7B backbone, respectively. Pairwise human evaluation suggests a preference for GenRM-guided explanations in visual grounding on both datasets. These results suggest that reasoning-aware post-training can improve detection performance while encouraging more evidence-grounded explanations.
