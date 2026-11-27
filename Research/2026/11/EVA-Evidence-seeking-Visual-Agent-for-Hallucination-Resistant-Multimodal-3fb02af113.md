---
title: "EVA: Evidence-seeking Visual Agent for Hallucination-Resistant Multimodal Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33706"
tags: ["EVA", "视觉Agent", "证据验证"]
---

# EVA: Evidence-seeking Visual Agent for Hallucination-Resistant Multimodal Reasoning

论文提出EVA视觉证据寻求Agent，通过迭代工具重规划与证据一致性验证提升多模态推理可靠性。

[阅读原文](https://arxiv.org/abs/2611.33706)

## 内容

arXiv:2611.33706v1 Announce Type: new
Abstract: Hallucinations in multimodal large language models (MLLMs) often arise from visual assumptions that go unchecked. Self-reflection, multi-agent debate, and counterfactual verification can reinforce erroneous conclusions when they rely on the same unverified visual assumptions. External visual tools can provide verifiable evidence, but models may select the wrong tools, supply incorrect parameters, or ignore or contradict the evidence they obtain. In this work, we propose EVA, an Evidence-seeking Visual Agent that reframes multimodal reasoning as an explicit process of evidence acquisition and verification. At the core of EVA is a unified evidence-grounded execution pipeline designed to address the above challenges through two tightly coupled mechanisms. First, we introduce Iterative Tool Replanning, which dynamically refines tool selection and parameters based on intermediate observations, improving the reliability of tool usage. Second, we develop Evidence Consistency Verification, an answer validation mechanism that improves alignment between the final prediction and the collected evidence, mitigating evidence--reasoning inconsistencies. In addition, to balance robustness and efficiency, EVA incorporates Selective Evidence Routing, an adaptive fast--slow reasoning strategy that determines when external evidence is necessary. Visually straightforward queries are handled via direct reasoning, while complex or high-risk cases trigger tool-based evidence acquisition. By jointly addressing how to reliably acquire evidence and how to use it consistently, EVA transforms multimodal reasoning from passive answer validation into explicit evidence-backed decision making. Experimental results demonstrate that EVA achieves significantly improved reasoning reliability over direct VLM inference and multi-agent methods, while maintaining efficiency through selective tool invocation.
