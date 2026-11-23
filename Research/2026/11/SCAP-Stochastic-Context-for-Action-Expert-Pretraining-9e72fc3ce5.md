---
title: "SCAP: Stochastic Context for Action Expert Pretraining"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27187"
tags: ["SCAP", "VLA预训练", "随机遮蔽"]
---

# SCAP: Stochastic Context for Action Expert Pretraining

提出随机遮蔽视觉与文本令牌的动作专家预训练，真机三任务平均成功率76.67%。

[阅读原文](https://arxiv.org/abs/2611.27187)

## 内容

arXiv:2611.27187v1 Announce Type: new
Abstract: Single-modality action-expert pretraining controls competition from visual shortcuts before vision--language--action (VLA) adaptation. Yet single-modality pretraining can impair the vision--language interactions needed for subsequent joint prediction. We construct a diagnostic model in which VA or LA pretraining can disable an initially active pathway for joint vision--language modeling. In this model, subsequent training with complete visual and language inputs cannot restore the pathway, even with unlimited adaptation. We therefore introduce Stochastic Context for Action Expert Pretraining (SCAP), a new action-expert pretraining stage that precedes full-input training. During this stage, visual and text tokens are randomly masked before entering the VLM. In this unified diagnostic model, SCAP can preserve the joint vision--language modeling pathway during pretraining and subsequent full-input training. Compared with direct full-input training, it can also reduce reliance on visual shortcuts and increase reliance on language instructions. SCAP consistently improves performance across four different VLA architectures. In real-robot experiments, it achieves 76.67% average success across three instruction-conditioned manipulation tasks, outperforming full-input pretraining by 25 percentage points.
