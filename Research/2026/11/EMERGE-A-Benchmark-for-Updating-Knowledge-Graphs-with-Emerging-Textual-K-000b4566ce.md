---
title: "EMERGE: A Benchmark for Updating Knowledge Graphs with Emerging Textual Knowledge"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.03617"
tags: ["EMERGE", "知识图谱更新", "Wikidata"]
---

# EMERGE: A Benchmark for Updating Knowledge Graphs with Emerging Textual Knowledge

论文提出将文本段落与KG编辑操作配对的流水线，构建23.3万段维基百科对应119万次Wikidata编辑的时序基准EMERGE。

[阅读原文](https://arxiv.org/abs/2507.03617)

## 内容

arXiv:2507.03617v3 Announce Type: replace
Abstract: Knowledge Graphs (KGs) are structured knowledge repositories containing entities and relations between them. In this paper, we study the problem of automatically updating KGs over time in response to evolving knowledge in unstructured textual sources. Addressing this problem requires identifying a wide range of update operations based on the state of an existing KG at a given time and the information extracted from text. This contrasts with traditional information extraction pipelines, which extract knowledge from text independently of the current state of a KG. To address this challenge, we propose a generic and extensible pipeline that pairs textual passages with the KG edit operations they induce on a given KG snapshot. We instantiate this pipeline on the Wikidata knowledge graph and the English Wikipedia corpus to create EMERGE, a dataset of 233K Wikipedia passages associated with a total of 1.19 million KG edits across seven yearly Wikidata snapshots from 2019 to 2025. Our experimental results highlight key challenges in updating KG snapshots based on emerging textual knowledge, particularly in integrating knowledge expressed in text with the existing KG structure. We further show that KG access substantially improves executable updates and enables triple deprecation. These findings position EMERGE as a benchmark for developing methods that keep KGs up to date with emerging textual knowledge. The dataset (https://huggingface.co/datasets/klimzaporojets/emerge-benchmark) and code (https://github.com/klimzaporojets/emerge) are publicly available.
