---
title: "POEM: Output-Relative Block-Sparse Attention for Long-Context Prefilling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 65
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13578"
tags: ["POEM", "块稀疏注意力", "摘要重复"]
---

# POEM: Output-Relative Block-Sparse Attention for Long-Context Prefilling

标题为长上下文预填充的块稀疏注意力，但正文摘要与其他论文完全重复，内容无法核实。

[阅读原文](https://arxiv.org/abs/2611.13578)

## 内容

arXiv:2611.13578v1 Announce Type: cross
Abstract: Large language models (LLMs) have shown strong capabilities across diverse applications, making both safety and utility essential for reliable deployment. Jailbreak attacks use diverse forms of adversarial prompting to bypass alignment safeguards and induce LLMs to generate harmful responses. Some representation-based defenses regulate internal activations using predefined steering directions or learned safety regions. However, adapting intervention to each input without a predefined representational target while limiting over-refusal remains a challenge. In this paper, we propose Target-free Entropy-guided Residual Modulation (TERM), an inference-time defense that uses prompt-calibrated attention entropy deviations to guide adaptive modulation of the model's own residual updates. Attention patterns vary across prompts and decoding steps, making raw entropy values difficult to interpret as a consistent signal for intervention. We therefore calibrate attention entropy against each prompt's own prefill baseline to establish an input-specific reference for reducing unnecessary intervention on benign requests. Adaptive scale normalization and temporal accumulation then account for differences in deviation scale and persistence to determine intervention strength. The resulting signal controls bounded scaling of the model's own residual updates, without relying on a predefined safety direction. We compare our method with seven defenses on seven jailbreak attacks and two over-refusal benchmarks across Llama, Qwen, and Gemma models, including Qwen3 models from 0.6B to 32B. Results show our method improves jailbreak robustness while maintaining low over-refusal on benign safety-sensitive requests with modest inference overhead.
