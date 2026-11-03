---
title: "ElectroChemLLM: A Multimodal LLM Pipeline for High-Fidelity Electrochemical Informatics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00638"
tags: ["ElectroChemLLM", "多模态抽取", "电化学数据库"]
---

# ElectroChemLLM: A Multimodal LLM Pipeline for High-Fidelity Electrochemical Informatics

ElectrochemLLM多模态流水线从PDF抽取电解质与电极等结构化记录，F1 0.97，已构建1.5万篇文献数据库。

[阅读原文](https://arxiv.org/abs/2611.00638)

## 内容

arXiv:2611.00638v1 Announce Type: new
Abstract: Electrochemistry is central to solving many modern-day challenges, including energy storage systems for a sustainable future, and its advancement relies heavily on the data from past findings. Existing automated pipelines are limited by text-only architectures, context fragmentation, and numerical hallucinations - collectively preventing accurate, large-scale curation of property databases. We introduce ElectrochemLLM, a multimodal information extraction pipeline that jointly identifies structured electrochemical records encompassing electrolyte compositions, electrode materials, cell configurations, and their measured physicochemical properties from unstructured scientific PDFs at scale. By combining hybrid document parsing with vision-capable LLM orchestration, the pipeline extracts verifiable, structured data across text, tables, and figures. Evaluated on the battery-electrolyte subset of our manually annotated benchmark of 232 papers, ElectrochemLLM achieves an F-1 score of 0.97, and has been applied to curate ElectroChemDB, a structured database spanning 15,000 electrochemical research articles. We demonstrate the utility of this resource by training machine learning models for electrolyte property prediction, illustrating a complete pathway from unstructured literature to predictive materials discovery.
