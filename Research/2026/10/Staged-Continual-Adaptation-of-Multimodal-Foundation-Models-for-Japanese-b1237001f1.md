---
title: "Staged Continual Adaptation of Multimodal Foundation Models for Japanese Financial Documents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27904"
tags: ["多模态后训练", "阶段消融", "日语金融"]
---

# Staged Continual Adaptation of Multimodal Foundation Models for Japanese Financial Documents

跟踪8.4B多模态模型三阶段后训练，发现阶段贡献不可加，最佳检查点依任务而定。

[阅读原文](https://arxiv.org/abs/2610.27904)

## 内容

arXiv:2610.27904v1 Announce Type: new
Abstract: Staged post-training of multimodal foundation models chains vision-language alignment, reasoning distillation, and domain tuning, yet how each phase trades capabilities against the others remains under-characterised. Tracking an 8.4B-parameter model from an un-fine-tuned baseline through three training phases on Japanese financial documents (evaluated on five text-input benchmarks), we find the phases interact non-additively: math-only distillation overwrites the financial knowledge acquired earlier even as procedural math skill survives, and the domain phase repairs more than it installs. A skip-phase ablation is best for domain knowledge but forfeits numerical-reasoning gains, so per-phase contributions are not decomposable and the best checkpoint is task-dependent, with implications for checkpoint retention and scheduling rather than added stages.
