---
title: "KV-Cache Patching: Tracing How and Where Fine-Tuned Behaviors Arise"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41480"
tags: ["KV-Cache", "LoRA", "行为溯源"]
---

# KV-Cache Patching: Tracing How and Where Fine-Tuned Behaviors Arise

提出KV-Cache Patching，将LoRA微调模型KV缓存替换进基座以追踪行为来源，发现效果集中于少数关键位置与系统提示token。

[阅读原文](https://arxiv.org/abs/2610.41480)

## 内容

arXiv:2610.41480v1 Announce Type: new
Abstract: Fine-tuning a language model changes how it responds, but where is this fine-tuned behavior instantiated? To better understand this, we evaluate whether the change in model behavior arises only during the generation of the answer tokens where the change manifests, or whether altered processing of previous tokens causes it via the attention mechanism. For this, we patch the KV cache from a LoRA fine-tuned model into the unmodified base model, and vice versa. Our results show that for some behaviors, like responding in German or emergent misalignment, patching the KV cache can indeed transfer them from the fine-tuned to the base model. Correspondingly, patching the KV cache from base to fine-tune can partially or fully remove fine-tuned behavior. Furthermore, we find that the effect of patching grows with how much of the KV cache is patched and concentrates at a few pivotal positions, with system-prompt and chat-template tokens having disproportionate influence.
