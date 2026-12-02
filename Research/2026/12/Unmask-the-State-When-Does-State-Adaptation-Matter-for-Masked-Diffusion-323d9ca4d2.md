---
title: "Unmask the State: When Does State Adaptation Matter for Masked Diffusion Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.33355"
tags: ["掩码扩散", "解掩码策略", "状态自适应"]
---

# Unmask the State: When Does State Adaptation Matter for Masked Diffusion Language Models

将掩码扩散模型推理拆为五个轴，提出按状态机会选择性自适应，在LLaDA-8B上捕获56.9%机会。

[阅读原文](https://arxiv.org/abs/2609.33355)

## 内容

arXiv:2609.33355v2 Announce Type: replace
Abstract: Masked diffusion language models (MDMs) admit flexible generation orders, making the unmasking strategy an inference decision. Existing methods vary in how they prioritize positions, control parallelism, restrict selection regions, revise predictions, or plan future denoising, yet it remains unclear when these choices should change during generation. We study this question through strategy reversals, where an alternative action becomes preferable to a fixed choice. We organize MDM inference into five axes (score, cardinality, region, commitment, and planning) and define adaptation opportunity as the one-step utility advantage of the best candidate action over a validation-selected fixed action. This view shows that adaptation value depends on both the frequency and magnitude of such reversals. Across three MDMs and ten tasks, adaptation opportunities are highly heterogeneous, with some regimes exhibiting concentrated and predictable one-step gains. This motivates selective adaptation: lightweight detectors calibrated on validation prompts identify high-opportunity states, capturing, for example, 56.9% of the candidate-set oracle opportunity by adapting only the top 10% of states on LLaDA-8B constrained JSON filling. Our transition-level results suggest that state adaptation is most useful when applied selectively rather than uniformly.
