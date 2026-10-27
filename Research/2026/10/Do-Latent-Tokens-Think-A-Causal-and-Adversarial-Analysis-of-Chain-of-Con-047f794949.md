---
title: "Do Latent Tokens Think? A Causal and Adversarial Analysis of Chain-of-Continuous-Thought"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.21711"
tags: ["COCONUT", "潜在token", "捷径依赖"]
---

# Do Latent Tokens Think? A Causal and Adversarial Analysis of Chain-of-Continuous-Thought

因果与对抗分析显示COCONUT潜在token几乎不含推理信息，主要靠数据集伪线索提分。

[阅读原文](https://arxiv.org/abs/2512.21711)

## 内容

arXiv:2512.21711v2 Announce Type: replace
Abstract: Latent tokens are gaining attention for enhancing reasoning in large language models (LLMs), yet their internal mechanisms remain unclear. This paper examines the problem from a reliability perspective, uncovering fundamental weaknesses: latent tokens function as uninterpretable placeholders rather than encoding faithful reasoning. While resistant to perturbation, they promote shortcut usage over genuine reasoning. We focus on Chain-of-Continuous-Thought (COCONUT), which claims better efficiency and stability than explicit Chain-of-Thought (CoT) while maintaining performance. We investigate this through two complementary approaches. First, steering experiments perturb specific token subsets, namely COCONUT and explicit CoT. Unlike CoT tokens, COCONUT tokens show minimal sensitivity to steering and lack reasoning-critical information. Second, shortcut experiments evaluate models under biased and out-of-distribution settings. Results on MMLU and HotpotQA demonstrate that COCONUT consistently exploits dataset artifacts, inflating benchmark performance without true reasoning. These findings reposition COCONUT as a pseudo-reasoning mechanism: it generates plausible traces that conceal shortcut dependence rather than faithfully representing reasoning processes.
