---
title: "Multi-Target Few-Shot Prompting with Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22294"
tags: ["扩散语言模型", "多目标补全", "少样本"]
---

# Multi-Target Few-Shot Prompting with Diffusion Language Models

提出扩散语言模型的多目标少样本提示方法，通过选择性掩码构造似然比奖励，在补全与代码重构任务上提升准确率。

[阅读原文](https://arxiv.org/abs/2610.22294)

## 内容

arXiv:2610.22294v1 Announce Type: new
Abstract: Few-shot prompting is useful when instructions and rewards are hard to specify. One such application is editing by example, where a demonstrated formatting change or API migration may need to be applied across multiple sites. However, such edits often depend on both left and right context, making generation with causal autoregressive models awkward. We therefore introduce multi-target few-shot prompting with diffusion language models, where examples guide the infilling of multiple masked regions within a shared canvas. To address the known challenge of reliably following demonstrations in few-shot prompting, we further leverage selective masking of the canvas to derive a likelihood-ratio reward that favors example-supported infills. Across few-shot prompting benchmarks and software refactoring case studies, we find that demonstrations improve infilling accuracy, with example guidance yielding further gains in several settings.
