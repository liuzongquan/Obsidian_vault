---
title: "From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01462"
tags: ["知识图谱", "信息抽取", "肩周炎日记"]
---

# From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction

用豆包LLM从4232字肩周炎治疗日记抽取127条四字段记录，构建103节点Neo4j知识图谱。

[阅读原文](https://arxiv.org/abs/2612.01462)

## 内容

arXiv:2612.01462v1 Announce Type: cross
Abstract: Taking a ten-year treatment diary of frozen shoulder written by the third author as the data source, this paper uses a large language model(LLM) to perform information extraction and construct a frozen shoulder knowledge graph. Each extracted record takes a fixed four-field form (thing, disease, effect, record), in which 'thing' denotes drugs, foods, behaviors and other factors acting on the disease, 'disease' is confined to frozen shoulder and triceps brachii soreness, and 'effect' is confined to effective, ineffective and aggravating; each record quotes the corresponding original sentence verbatim so that it can be traced back manually. The 4232-character diary is split at paragraph boundaries into 6 chunks, each of which is sent to the cloud-based Doubao LLM to output a JSON array; the whole extraction takes 43 s and yields 127 records. The records are then written into the Neo4j graph database with MERGE statements, forming a knowledge graph of 103 nodes and 127 relationships. The results show that a colloquial treatment diary can be converted, through information extraction with a general-purpose LLM, into a visualizable and queryable knowledge graph.
