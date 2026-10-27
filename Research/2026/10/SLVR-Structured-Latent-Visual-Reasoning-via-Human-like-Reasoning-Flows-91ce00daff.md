---
title: "SLVR: Structured Latent Visual Reasoning via Human-like Reasoning Flows"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10563"
tags: ["SLVR", "隐式视觉推理", "分阶段监督"]
---

# SLVR: Structured Latent Visual Reasoning via Human-like Reasoning Flows

SLVR把多模态推理组织为规划、接地、证据选择等类型化隐阶段并分别监督，MMVP提升9.4、BLINK Relation提升14.2。

[阅读原文](https://arxiv.org/abs/2610.10563)

## 内容

arXiv:2610.10563v2 Announce Type: replace
Abstract: Multimodal large language models (MLLMs) often answer visual reasoning questions by relying on linguistic priors rather than task-relevant visual evidence. Textual chain-of-thought reasoning can partially mitigate this issue by encouraging models to decompose visual questions into intermediate evidence-seeking steps, but generating these steps autoregressively increases inference cost. Latent reasoning avoids explicit rationale generation, but existing approaches provide limited control over what intermediate states encode, making it difficult to impose separate supervision for planning, grounding, and evidence selection. We propose Structured Latent Visual Reasoning (SLVR), a training framework that bridges explicit chain-of-thought and latent reasoning by organizing multimodal reasoning into typed latent stages for planning, grounding, evidence selection, and reasoning integration.
SLVR first trains the model to rely on the image by masking answer-revealing text and contrasting the correct answer with visually plausible distractors. It then organizes reasoning into latent stages for planning, grounding, evidence selection, and integration, supervising each stage with the corresponding signal: plans, boxes, visual evidence, and final rationales. This gives latent reasoning an explicit functional structure while avoiding generated textual chains at inference time.
Built on Qwen2.5-VL-7B, SLVR improves consistently across multimodal reasoning benchmarks, with absolute gains of +9.4 on MMVP and +14.2 on BLINK Relation, as well as improvements on V\*, MathVista, and ChartQA. These results suggest that structured latent supervision can improve fine-grained visual reasoning without the decoding overhead of textual CoT. Project page is available \href{https://bogao-code.github.io/SLVR/}{here}.
