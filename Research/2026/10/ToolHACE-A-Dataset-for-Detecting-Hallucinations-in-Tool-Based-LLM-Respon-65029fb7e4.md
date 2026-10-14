---
title: "ToolHACE: A Dataset for Detecting Hallucinations in Tool-Based LLM Responses"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17125"
tags: ["ToolHACE", "幻觉检测", "工具增强"]
---

# ToolHACE: A Dataset for Detecting Hallucinations in Tool-Based LLM Responses

发布ToolHACE跨度级基准，检测工具调用后LLM响应中的幻觉，发现专用训练仍具挑战。

[阅读原文](https://arxiv.org/abs/2610.17125)

## 内容

arXiv:2610.17125v1 Announce Type: new
Abstract: Tool-augmented language models ground their responses in external tool outputs, improving reliability beyond parametric knowledge alone. However, even when the correct tool is called and returns accurate information, models may still contradict such outputs, omit critical details, or generate unsupported claims. Existing hallucination benchmarks for tool-augmented dialogue primarily focus on the tool-calling stage, evaluating whether the correct tool and arguments are selected, while overlooking errors that arise during post-tool response generation. To address this gap, we introduce ToolHACE, a span-level benchmark for hallucination detection in tool-augmented LLM responses, covering five fine-grained hallucination categories. Through extensive experiments with modern hallucination detectors, we show that post-tool-call hallucinations are widespread and remain challenging to detect. Our results further demonstrate that effective detection requires training on specialized tool-augmented corpora, while transfer from tool-agnostic hallucination datasets performs poorly in this setting. These findings highlight the need for dedicated benchmarks and models for reliable hallucination detection in tool-augmented language systems.
