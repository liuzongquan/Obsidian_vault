---
title: "Encoding Context into LLM Weights: What Makes It Context?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17686"
tags: ["上下文编码", "LLM权重", "测试时更新"]
---

# Encoding Context into LLM Weights: What Makes It Context?

研究将上下文编码进LLM权重，通过标识符和提示框架恢复上下文角色，提升条件推理。

[阅读原文](https://arxiv.org/abs/2610.17686)

## 内容

arXiv:2610.17686v1 Announce Type: new
Abstract: Longer contexts allow large language models (LLMs) to condition their predictions on more information, but inference costs grow prohibitively with context length. An emerging alternative uses test-time updates to encode context as temporary changes to model weights. However, encoding this information into weights that already represent general knowledge obscures its role as context, so the LLM may fail to use it properly to condition subsequent inference. To restore this contextual role, we first associate each context with an identifier during encoding, thereby distinguishing the newly encoded information from pre-existing knowledge. Invoking the identifier at inference then enables the LLM to recite the encoded context. Nevertheless, successful recitation does not ensure that the LLM will use the recalled information as context. We therefore further introduce a prompting framework that explicitly guides the LLM to use this information as context. Across diverse controlled tasks and practical benchmarks, our method outperformed the baseline using only off-the-shelf LLMs, showing its advances in context encoding.
