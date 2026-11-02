---
title: "HyperRepair: Recovering Forgotten General Capabilities of Fine-Tuned Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41147"
tags: ["HyperRepair", "能力恢复", "超网络"]
---

# HyperRepair: Recovering Forgotten General Capabilities of Fine-Tuned Language Models

提出HyperRepair，用超网络生成修复侧网，在12个LoRA适配与15个通用基准上恢复93.4%通用分并保留99.5%领域分。

[阅读原文](https://arxiv.org/abs/2610.41147)

## 内容

arXiv:2610.41147v1 Announce Type: new
Abstract: Fine-tuning improves a language model's performance in a target domain but can weaken its general capabilities. Existing methods often face a trade-off between general capabilities and domain specialization, making it difficult to preserve both. We introduce HyperRepair, a framework for recovering general capabilities while retaining domain specialization at only inference cost. To make recovery generalizable across models sharing a pretrained backbone, HyperRepair learns a hypernetwork from repairs trained on source models. The hypernetwork uses activation fingerprints that summarize changes from the pretrained backbone to generate a tailored Repairing Side Net (RSN), whose prompt-conditioned gate applies corrections selectively. This enables recovery on models from unseen adaptation domains without target-domain examples or additional optimization. We evaluate HyperRpair across two model families, 12 LoRA adaptation datasets, and 15 general benchmarks. On the default split, HyperRepair achieves 93.4% of the base models' average general score while retaining 99.5% of the fine-tuned models' average domain score.
