---
title: "LongCapHarness: Capability-Guided Auto-Harnessing for Long-Context Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10463"
tags: ["LongCap", "长上下文", "能力编排"]
---

# LongCapHarness: Capability-Guided Auto-Harnessing for Long-Context Reasoning

提出LongCapHarness递归改进能力原语与控制逻辑，无需数据合成或后训练即提升长上下文推理。

[阅读原文](https://arxiv.org/abs/2611.10463)

## 内容

arXiv:2611.10463v1 Announce Type: new
Abstract: Existing methods enhancing an LLM's long-context reasoning capability often rely on data synthesis and follow-up LLM post-training. However, the data synthesis strategy and the post-training recipes are empirically driven and computationally intensive. In this work, we propose a new framework, dubbed LongCapHarness, to instead harness the underlying capabilities for long-context reasoning. The harnessing process recursively revises and updates capability primitive implementation, capability state and control logic through recursive self-improvement on the development set. With neither data synthesis nor LLM post-training, LongCapHarness is applied to Llama3-8B and transferred to Qwen2.5-3B. LongCapHarness substantially outperforms recent data-synthesis-based baselines on HELMET and RULER benchmarks; its estimated development cost is less than 50% of the estimated training costs of NExtLong and PolicyLong. We hope these results motivate further research into harnessing the latent capabilities of LLMs to solve tasks beyond their explicit training.
