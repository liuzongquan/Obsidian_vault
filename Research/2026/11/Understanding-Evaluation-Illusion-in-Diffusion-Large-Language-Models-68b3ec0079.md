---
title: "Understanding Evaluation Illusion in Diffusion Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29228"
tags: ["扩散语言模型", "评估不一致", "提示模板"]
---

# Understanding Evaluation Illusion in Diffusion Large Language Models

系统评测扩散语言模型解码方法，发现性能增益高度依赖提示模板，导致基准排名不一致。

[阅读原文](https://arxiv.org/abs/2606.29228)

## 内容

arXiv:2606.29228v3 Announce Type: replace
Abstract: Despite the capability of parallel decoding, diffusion large language models (dLLMs) require many denoising steps to maintain generation quality, motivating recent research on efficient decoding strategies. However, existing studies have reported inconsistent benchmark results even in seemingly identical evaluation settings, undermining the reliability of conclusions about dLLM decoding. To understand this issue, we perform a comprehensive empirical study of existing dLLM decoding methods across diverse evaluation protocols. Our analysis reveals that the performance gains of decoding methods are highly prompt-dependent, resulting in inconsistent rankings of methods across prompt templates. We further attribute this evaluation inconsistency to the high sensitivity of parallel decoding methods to prompt design, where even minor prompt variations can significantly alter generation behavior. Notably, we find that a well-chosen prompt template can yield markedly greater accuracy gains than simply increasing the decoding budget. Beyond prompt templates, our experiments indicate that other commonly overlooked evaluation settings can also affect the assessment of decoding methods. Based on these findings, we provide practical guidelines for reliably evaluating decoding methods for diffusion large language models.
