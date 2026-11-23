---
title: "HR-Merge: Model Merging with Headroom-Weighted Residual Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27377"
tags: ["HR-Merge", "模型合并", "LoRA"]
---

# HR-Merge: Model Merging with Headroom-Weighted Residual Refinement

提出免训练模型合并包装HR-Merge，按各任务验证余量加权残差再合并，LLaMA-3 8B六个NLI适配器归一化准确率由93.29升至94.29。

[阅读原文](https://arxiv.org/abs/2611.27377)

## 内容

arXiv:2611.27377v1 Announce Type: cross
Abstract: Model merging combines experts fine-tuned from a shared backbone, such as LoRA adapters of a large language model, into one multi-task model without further training. Existing methods apply one rule to every task, yet the accuracy they lose is uneven across tasks. We show that the lost accuracy remains recoverable from each task's residual, its task vector minus the merged update, and that a task's validation headroom, the share of its expert validation accuracy the merge loses, indicates where recovery pays off. Residuals from different tasks interfere, so they must be merged rather than summed. We propose HR-Merge, a training-free wrapper around any merging method. It weights each residual by its task's headroom, re-merges the weighted residuals with the base operator, and adds the result back at a strength selected on validation, falling back to the base merge when no strength helps. On six NLI adapters of LLaMA-3 8B, HR-Merge lifts TIES from 93.29 to 94.29 normalized accuracy, above all tested bases, mainly by recovering its weakest task. In vision, on three CLIP backbones, up to 20 tasks, and LoRA merging, it generally improves or preserves base accuracy and yields the best model in every setting.
