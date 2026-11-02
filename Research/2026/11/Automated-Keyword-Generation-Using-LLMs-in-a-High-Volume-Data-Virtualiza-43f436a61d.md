---
title: "Automated Keyword Generation Using LLMs in a High-Volume Data Virtualization Service"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41893"
tags: ["虚拟数据集", "关键词生成", "LLM策略对比"]
---

# Automated Keyword Generation Using LLMs in a High-Volume Data Virtualization Service

比较五种LLM文本选取策略为数据虚拟化服务自动生成关键词，发现效果取决于文本描述质量。

[阅读原文](https://arxiv.org/abs/2610.41893)

## 内容

arXiv:2610.41893v1 Announce Type: new
Abstract: In modern data infrastructure, a data virtualization service (DVS) allows users to create many versions of source datasets for different processing tasks. For example, a multivariate or multi-modality dataset can be used for different machine learning tasks (e.g., classification, detection, segmentation, forecasting, and so on). Data selection, participation, integration, and preprocessing in different tasks result in many virtual datasets [Khan et al., SSC 2026]. Meanwhile, different users need to discover existing virtual datasets frequently and easily to avoid duplicate efforts. To enable an effective search engine in a DVS, it is desirable to automatically generate keywords for each virtual dataset. In this work, we present a solution for generating keywords for virtual datasets using large language models (LLMs). We propose five strategies for selecting different collections of text data for processing by the LLMs. We applied the five strategies to virtual datasets created in five application case studies with different source datasets. We conducted experiments with three LLM generators and two embedding techniques. The experiments show that the performances of the five strategies depend on the quality of the text descriptions. The results help us adopt a multi-strategy implementation of a new keyword generation service (KGS) as part of an extended DVS. The work demonstrates that the capability of automated keyword generation is indispensable for a high-volume DVS that is dataset-rich and frequently accessed.
