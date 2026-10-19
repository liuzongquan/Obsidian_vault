---
title: "Cross-Layer Attention Probing for Fine-Grained Hallucination Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.09700"
tags: ["CLAP", "幻觉检测", "跨层探针"]
---

# Cross-Layer Attention Probing for Fine-Grained Hallucination Detection

CLAP将残差流激活作为联合序列做跨层注意力探针，在五个模型三个任务上改进幻觉检测并支持检测后缓解。

[阅读原文](https://arxiv.org/abs/2509.09700)

## 内容

arXiv:2509.09700v2 Announce Type: replace
Abstract: With the large-scale adoption of Large Language Models (LLMs) in various applications, there is a growing reliability concern due to their tendency to generate inaccurate text, i.e. hallucinations. In this work, we propose Cross-Layer Attention Probing (CLAP), a novel activation probing technique for hallucination detection, which processes the LLM activations across the entire residual stream as a joint sequence. Our empirical evaluations using five LLMs and three tasks show that CLAP improves hallucination detection compared to baselines on both greedy decoded responses as well as responses sampled at higher temperatures, thus enabling fine-grained detection, i.e. the ability to disambiguate hallucinations and non-hallucinations among different sampled responses to a given prompt. This allows us to propose a detect-then-mitigate strategy using CLAP to reduce hallucinations and improve LLM reliability compared to direct mitigation approaches. Finally, we show that CLAP maintains high reliability even when applied out-of-distribution. Code available at: https://github.com/itsmemala/CLAP
