---
title: "Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05807"
tags: ["Lens-MoRE", "图像编辑", "MoE后训练"]
---

# Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training

提出4B统一生成编辑模型Lens-MoRE，用MoE-NFT与MoRE-OPD后训练平衡T2I与编辑任务。

[阅读原文](https://arxiv.org/abs/2612.05807)

## 内容

arXiv:2612.05807v1 Announce Type: new
Abstract: We present Lens-MoRE, a 4B model for unified text-to-image (T2I) generation and instruction-based editing within a single model. Building upon the pretrained Lens T2I model, we construct Lens-Edit-200M with 203M editing pairs and develop Lens-1.5-Base through continual pretraining and supervised fine-tuning. To further enhance both generation and editing, we investigate unified post-training, which remains challenging due to conflicting optimization objectives within shared parameters. Existing post-training approaches struggle to balance these relationships: joint multi-task reinforcement learning (RL) may suffer from optimization interference, whereas independently trained experts followed by on-policy distillation (OPD) overlook cross-task synergies during specialization and may introduce conflicting supervision during consolidation. To address these limitations, we propose a unified post-training framework combining mixture-of-experts negative-aware fine-tuning (MoE-NFT) and MoE-guided on-policy distillation (MoRE-OPD). MoE-NFT jointly optimizes an always-active shared expert and sparsely activated private experts under unified multi-dimensional rewards. Its learned condition-aware gates compose expert updates within one teacher, providing input-dependent velocity supervision. MoRE-OPD queries this frozen routed teacher on student-generated states and consolidates its capabilities into a single dense model through velocity matching, with base-referenced extrapolation refining the target. Experiments across six T2I and editing benchmarks demonstrate the effectiveness of the complete framework while retaining single-model inference without expert routing.
