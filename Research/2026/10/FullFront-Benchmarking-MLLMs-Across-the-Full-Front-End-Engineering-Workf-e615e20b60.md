---
title: "FullFront: Benchmarking MLLMs Across the Full Front-End Engineering Workflow"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.17399"
tags: ["FullFront", "前端工程", "MLLM基准"]
---

# FullFront: Benchmarking MLLMs Across the Full Front-End Engineering Workflow

提出FullFront基准覆盖网页设计、视觉感知问答与代码生成三阶段，评测显示MLLM与人类专家差距显著。

[阅读原文](https://arxiv.org/abs/2505.17399)

## 内容

arXiv:2505.17399v4 Announce Type: replace
Abstract: Front-end engineering involves a complex workflow where engineers conceptualize designs, translate them into code, and iteratively refine the implementation. While recent benchmarks primarily focus on converting visual designs to code, we present FullFront, a benchmark designed to evaluate Multimodal Large Language Models (MLLMs) \textbf{across the full front-end development pipeline}. FullFront assesses three fundamental tasks that map directly to the front-end engineering pipeline: Webpage Design (conceptualization phase), Webpage Perception QA (comprehension of visual organization and elements), and Webpage Code Generation (implementation phase). Unlike existing benchmarks that use either scraped websites with bloated code or oversimplified LLM-generated HTML, FullFront employs a novel, two-stage process to transform real-world webpages into clean, standardized HTML while maintaining diverse visual designs and avoiding copyright issues. Extensive testing of state-of-the-art MLLMs reveals significant limitations in page perception, code generation (particularly for image handling and layout), and interaction implementation. Our results quantitatively demonstrate performance disparities across models and tasks, and highlight a substantial gap between current MLLM capabilities and human expert performance in front-end engineering. The FullFront benchmark and code are available in https://github.com/Mikivishy/FullFront.
