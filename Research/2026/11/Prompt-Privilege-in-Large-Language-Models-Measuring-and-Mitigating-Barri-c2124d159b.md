---
title: "Prompt Privilege in Large Language Models: Measuring and Mitigating Barriers to Equitable AI Access"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.08942"
tags: ["提示词特权", "PES", "PET"]
---

# Prompt Privilege in Large Language Models: Measuring and Mitigating Barriers to Equitable AI Access

提出提示词特权概念与Prompt Equity Score指标，并用PET转写请求以缩小不同提示素养用户的表现差距。

[阅读原文](https://arxiv.org/abs/2608.08942)

## 内容

arXiv:2608.08942v2 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly used in healthcare, education, public services, and everyday decision making. They should provide comparable assistance regardless of users' literacy, communication style, or prompt-engineering expertise. However, research on prompt robustness primarily focuses on adversarial attacks, prompt injection, and prompt optimization, overlooking whether semantically equivalent requests receive different responses simply because they are phrased differently. We call this accessibility challenge "Prompt Privilege": users with greater prompting expertise obtain better model performance despite expressing the same underlying intent. To address this problem, we propose the Prompt Equity Score (PES), a metric for evaluating performance consistency across user populations, and the Prompt Equity Transformer (PET), an LLM-based agent that automatically transforms user requests into semantically equivalent prompts while preserving their intent. PET shifts prompt optimization from users to AI systems, serving as an accessibility layer between users and foundation models. Experiments on MedQA reveal measurable prompt privilege, with statistically significant performance disparities between low-literacy and expert-prompting cohorts. Applying PET reduces these differences, with no pairwise cohort differences reaching statistical significance in our evaluation. These results suggest that accessibility-oriented prompt normalization can improve equitable AI access. By introducing prompt privilege as a new dimension of AI accessibility and PET as a practical solution, this work advances system-centered accessibility and provides a foundation for fairer, more trustworthy, and more inclusive AI systems.
