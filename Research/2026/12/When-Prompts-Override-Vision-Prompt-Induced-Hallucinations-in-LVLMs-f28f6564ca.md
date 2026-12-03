---
title: "When Prompts Override Vision: Prompt-Induced Hallucinations in LVLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.21911"
tags: ["HalluScope", "提示诱导幻觉", "LVLM"]
---

# When Prompts Override Vision: Prompt-Induced Hallucinations in LVLMs

提出HalluScope基准，认定幻觉主要源于对文本指令先验的过度依赖，并用偏好优化缓解。

[阅读原文](https://arxiv.org/abs/2604.21911)

## 内容

arXiv:2604.21911v2 Announce Type: replace-cross
Abstract: Despite impressive progress in capabilities of large vision-language models (LVLMs), these systems remain vulnerable to hallucinations, i.e., outputs that are not grounded in the visual input. Prior work has attributed hallucinations in LVLMs to factors such as limitations of the vision backbone or the dominance of the language component, yet the relative importance of these factors remains unclear. To resolve this ambiguity, We propose HalluScope, a benchmark to better understand the extent to which different factors induce hallucinations. Our analysis indicates that hallucinations largely stem from excessive reliance on textual priors and background knowledge, especially information introduced through textual instructions. To mitigate hallucinations induced by textual instruction priors, we propose HalluVL-DPO, a framework for fine-tuning off-the-shelf LVLMs towards more visually grounded responses. HalluVL-DPO leverages preference optimization using a curated training dataset that we construct, guiding the model to prefer grounded responses over hallucinated ones. We demonstrate that our optimized model effectively mitigates the targeted hallucination failure mode, while preserving or improving performance on other hallucination benchmarks and visual capability evaluations. Our code and data are publicly available at https://pegah-kh.github.io/projects/prompts-override-vision/ .
