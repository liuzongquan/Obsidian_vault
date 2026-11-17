---
title: "VISTAQA: Benchmarking Joint Visual Question Answering and Pixel-Level Evidence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20676"
tags: ["VISTAQA", "像素级证据", "GROVE指标"]
---

# VISTAQA: Benchmarking Joint Visual Question Answering and Pixel-Level Evidence

发布联合评估答案与像素级证据的VISTAQA基准，含1157条专家样本与GROVE统一指标，最强系统仍表现有限。

[阅读原文](https://arxiv.org/abs/2605.20676)

## 内容

arXiv:2605.20676v2 Announce Type: replace
Abstract: Establishing a clear link between model predictions and the visual evidence that supports them is critical for transparency and reliability in multimodal reasoning, yet current multimodal large language model (MLLM) evaluations do not explicitly enforce this alignment. Existing benchmarks assess either textual answer correctness or pixel-level localization in isolation, leaving the coupling of reasoning and grounding an open challenge. We introduce VISTAQA, a comprehensive benchmark for joint evaluation of free-form answer correctness and pixel-level evidence grounding in visual question answering. VISTAQA comprises 1,157 expert-curated samples spanning six task types and six visual domains, ranging from direct perception to compositional and relational reasoning. VISTAQA requires models to not only answer correctly, but to also provide precise segmentation masks that support their answers. It also includes hallucination-aware examples where no valid visual evidence exists. To support this enhanced evaluation, we introduce GROVE, a unified evaluation metric that enforces joint correctness by combining textual accuracy and grounding quality via a per-sample geometric mean, ensuring neither dimension can compensate for deficiencies in the other. Comprehensive experiments across grounding-aware models and hybrid pipelines with general-purpose MLLMs reveal that even the strongest systems achieve limited performance under GROVE, highlighting a substantial gap between answer accuracy and visual evidence alignment. Project page can be found at https://vistaqa.github.io.
