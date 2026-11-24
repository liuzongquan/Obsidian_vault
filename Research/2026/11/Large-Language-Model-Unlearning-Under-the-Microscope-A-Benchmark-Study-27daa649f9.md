---
title: "Large Language Model Unlearning Under the Microscope: A Benchmark Study"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.07626"
tags: ["LLM遗忘", "基准评测", "Open-QA"]
---

# Large Language Model Unlearning Under the Microscope: A Benchmark Study

梳理12种LLM遗忘方法并引入Open-QA指标，揭示MCQ评估高估遗忘效果。

[阅读原文](https://arxiv.org/abs/2510.07626)

## 内容

arXiv:2510.07626v2 Announce Type: replace-cross
Abstract: Machine unlearning for large language models (LLMs), known as LLM unlearning, aims to remove undesired data, knowledge, and behaviors while preserving model capabilities. Despite rapid progress over the past two years, research in LLM unlearning remains fragmented, with limited clarity on what constitutes effective unlearning and how it should be rigorously evaluated. In this work, we present a principled taxonomy of twelve recent stateful unlearning methods, grouped into three methodological families: divergence-driven optimization, representation misalignment, and rejection-based targeted unlearning. Building on this taxonomy, we revisit the evaluation of unlearning effectiveness (UE), utility retention (UT), and robustness (Rob), focusing on WMDP for hazardous knowledge and associated model capability removal. Our analysis shows that current evaluations, dominated by multiple-choice question (MCQ) accuracy, offer only a narrow perspective, often overstating success while overlooking model generation behavior. To address this gap, we introduce open question answering (Open-QA) metrics to better capture generative performance and reveal the strengths and limitations of different unlearning method families. Furthermore, we demonstrate that robustness requires finer-grained analysis. For example, vulnerabilities differ substantially between in-domain relearning and out-of-domain fine-tuning, even though both fall under model-level attacks. Through this study, we provide a full-stack re-examination of LLM unlearning and actionable guidance for designing and evaluating future methods. Code and model checkpoints are publicly available on GitHub and Hugging Face.
