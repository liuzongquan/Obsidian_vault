---
title: "MInfoVisQA: A Multilingual Benchmark for Information-Rich Visual Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21644"
tags: ["MInfoVisQA", "多语言VQA", "图表理解"]
---

# MInfoVisQA: A Multilingual Benchmark for Information-Rich Visual Question Answering

发布MInfoVisQA多语言信息图表问答基准，24种语言8960组配置，暴露跨语言鲁棒性差距。

[阅读原文](https://arxiv.org/abs/2611.21644)

## 内容

arXiv:2611.21644v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) excel in vision-language tasks; yet, whether they maintain consistent understanding of information-rich visuals (InfoVis) when the surface language changes remains unclear. To quantify this capability, we introduce MInfoVisQA, a parallel benchmark with 8,960 QA configurations derived from 128 seed instances across 24 languages. We construct seed-matched, language-parallel visuals and QA pairs by disentangling numerical-structural data from text and programmatically synchronizing translated labels. We evaluate 25 MLLMs under two settings: Language-Aligned QA (LQA, matching visual-text languages) and Cross-Language QA (XQA, fixed QA language with varying visual languages). The results show that aggregate accuracy masks substantial robustness gaps: two models with comparable mean LQA accuracy (80.4\%) exhibit performance spreads of 7.8 and 20.3 percentage points across languages. Moreover, all 25 models score lower with non-English visuals under fixed English QA, underscoring the need for cross-language sensitivity metrics.
