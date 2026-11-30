---
title: "Representational Inertia: Activation Stitching Reverses Fine-Tuned Behavior in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36390"
tags: ["表征惯性", "激活拼接", "微调"]
---

# Representational Inertia: Activation Stitching Reverses Fine-Tuned Behavior in Large Language Models

提出跨检查点激活拼接探针，发现微调模型在中间层接入前身激活即回退到基座行为，可用于攻击与加固对齐模型。

[阅读原文](https://arxiv.org/abs/2611.36390)

## 内容

arXiv:2611.36390v1 Announce Type: new
Abstract: Fine-tuning enables general-purpose language models to adapt to specific tasks and align with human preferences such as safety and truthfulness. Existing work has examined the representational changes induced by this process, yet it remains unclear how earlier representations remain functionally usable after training. We find that fine-tuned models retain backward compatibility with their precursor checkpoints, a property we call representational inertia. We investigate this property using cross-checkpoint activation stitching (CAST), a probe that supplies precursor activations at a selected layer while retaining the fine-tuned computation downstream. Across six pairs of base and aligned models, a single stitch at intermediate depth returns the model to precursor behavior, at depths that vary across models and behaviors. The fine-tuned blocks that still run downstream cannot restore what training installed. The reverted text remains fluent, indicating that those blocks process the precursor's representation rather than being disrupted by it. This exposes a novel vulnerability in aligned models by extracting undesired behavior such as harmful compliance and unlearned knowledge, using a single stitch with bad precursor representations at an intermediate layer. But it also enables possibilities to repair the models, as clean precursor activations suppress emergent misalignment and trained backdoors. Finally, the same intervention can be trained against to enhance robustness of models against unseen jailbreaks, complementing the benefits of existing adversarial training methods. Our findings show that fine-tuned models revert to base behavior when provided with base activations, with consequences for both the robustness of desired behavior and the correction of harmful changes.
