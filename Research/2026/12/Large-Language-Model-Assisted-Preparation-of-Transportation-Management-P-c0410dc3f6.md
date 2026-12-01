---
title: "Large Language Model-Assisted Preparation of Transportation Management Plans: A Case Study with WisDOT WisTMP System"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.10650"
tags: ["WisTMP", "交通管理计划", "本地微调"]
---

# Large Language Model-Assisted Preparation of Transportation Management Plans: A Case Study with WisDOT WisTMP System

基于WisDOT WisTMP系统用本地部署开源模型生成交通管理计划，微调优于少样本提示，但成本估算仍薄弱。

[阅读原文](https://arxiv.org/abs/2610.10650)

## 内容

arXiv:2610.10650v2 Announce Type: replace
Abstract: Work zones are critical yet hazardous components of transportation infrastructure, requiring carefully designed Transportation Management Plans (TMPs) to ensure safety and mobility. However, TMP preparation remains labor-intensive and heavily dependent on practitioner expertise. This paper proposes a domain-specific Large Language Model (LLM)-assisted framework to investigate the potential of locally deployable open-source LLMs for TMP content generation, leveraging the WisDOT WisTMP system as the application context. The framework fine-tunes multiple open-source LLMs across different model scales and deploys them locally to ensure data security. To support model training, we construct a domain-specific dataset from historical WisTMP documents by converting PDF files into structured question-answer pairs in JSON format. Experimental results show that fine-tuning significantly improves performance across standard text generation metrics and outperforms few-shot prompting. Further section-wise and strategy-level analyses reveal that, while LLMs achieve strong overall performance, they tend to over-generate strategies and struggle to produce project-specific justifications and accurate cost estimates. In addition, scaling from 7B/8B to 14B yields limited gains. These findings demonstrate the potential of LLMs to improve TMP preparation efficiency while highlighting remaining challenges in LLM-assisted TMP development.
