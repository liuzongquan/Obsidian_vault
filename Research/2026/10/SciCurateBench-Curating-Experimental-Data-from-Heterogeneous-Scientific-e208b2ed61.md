---
title: "SciCurateBench: Curating Experimental Data from Heterogeneous Scientific Literature with Verbal-Action Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14393"
tags: ["SciCurateBench", "LangPoli", "科学数据整编"]
---

# SciCurateBench: Curating Experimental Data from Heterogeneous Scientific Literature with Verbal-Action Agents

发布科学文献实验数据整编基准SciCurateBench，提出LangPoli系统，论文分类F1达83.16%。

[阅读原文](https://arxiv.org/abs/2610.14393)

## 内容

arXiv:2610.14393v1 Announce Type: new
Abstract: Scientific research increasingly depends on curating experimental data from literature. Scientific data curation requires verifying exact experimental conditions (e.g., specific assays, clinical outcomes, and data availability) across long, heterogeneous files, which is a highly time-consuming process. Existing benchmarks evaluate only broad relevance on short queries, failing to capture this complexity. We introduce SciCurateBench, a benchmark of 200 expert-annotated papers from major life-science journals that challenges systems to verify conjunctive biological experimental criteria from raw, unprocessed scientific literature. We show that plain LLMs and popular reasoning, tool-using, and feedback-based agents all struggle with this task. To study what makes the task tractable, we further propose LangPoli, an integrative system in which a policy agent generates natural language action guidelines that actor agents convert into executable tools. LangPoli showed strong performance on both Paper Classification (83.16% F1 vs. 58.22% for its base LLM) and Structured Information Retrieval, and also improves re-ranking on the public benchmarks of LitSearch, BEIR, and TREC. We further explore curriculum transfer, a method that distills generalizable strategies from solved tasks to accelerate the solving of related problems. We hope this work facilitates research in truly practical scientific AI assistance. The anonymized pre-release can be found from https://anonymous.4open. science/r/scicuratebench-D885/.
