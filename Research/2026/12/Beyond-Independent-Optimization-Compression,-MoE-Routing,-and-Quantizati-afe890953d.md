---
title: "Beyond Independent Optimization: Compression, MoE Routing, and Quantization Interactions in Multimodal Edge Intelligence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.20981"
tags: ["多模态边缘", "MoE路由", "视觉token压缩"]
---

# Beyond Independent Optimization: Compression, MoE Routing, and Quantization Interactions in Multimodal Edge Intelligence

综述百余篇多模态边缘高效推理工作，实验发现视觉token选择降低路由变化但不稳定提升准确率。

[阅读原文](https://arxiv.org/abs/2607.20981)

## 内容

arXiv:2607.20981v2 Announce Type: replace
Abstract: Large vision-language models (VLMs), multimodal large language models (MLLMs), and sparse mixture-of-experts (MoE) architectures face growing costs in moving, storing, routing, and quantizing multimodal representations under tight latency, memory, and energy budgets. This paper surveys over 100 works on efficient multimodal intelligence across five themes: visual token compression, token management in MLLMs and video, KV-cache optimisation, MoE routing and quantization, and hardware-aware edge deployment. A cross-stage framework distinguishes relationships supported by direct evidence from indirect evidence and open questions. We complement the survey with two empirical studies. First, evaluations on DeepSeek-VL2-Tiny, InternVL3.5-30B-A3B, Qwen3.5-35B-A3B, and Qwen3.5-122B-A10B across ScienceQA, MMMU-Pro, and MathVista show that L2-based visual-token selection consistently causes less expert-routing change than random selection across tested pruning budgets. However, lower routing change does not consistently yield higher task accuracy. Second, we introduce Temporal Routing Consistency (TRC), a measure of expert-assignment overlap across adjacent visual inputs. Sequence-order and clip-coherence controls validate its expected response on DeepSeek-VL2-Tiny and InternVL3.5-30B-A3B, but natural TRC variation shows no reliable association with answer correctness in either sample. Finally, we synthesise key design tensions in deployable multimodal systems: accuracy versus token budget, static versus adaptive compression, routing efficiency versus expert collapse, low-bit serving versus modality-specific degradation, and benchmark convenience versus end-to-end edge realism. The survey highlights the need to evaluate how efficiency interventions at one stage affect downstream model behaviour.
