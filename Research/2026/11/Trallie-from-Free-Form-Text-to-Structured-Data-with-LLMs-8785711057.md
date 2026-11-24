---
title: "Trallie: from Free-Form Text to Structured Data with LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30773"
tags: ["Trallie", "信息抽取", "结构化"]
---

# Trallie: from Free-Form Text to Structured Data with LLMs

开源Trallie框架，用LLM零少样本从多格式文档抽取结构化数据并自动归纳schema。

[阅读原文](https://arxiv.org/abs/2611.30773)

## 内容

arXiv:2611.30773v1 Announce Type: new
Abstract: Trallie is an open-source framework that leverages large language models (LLMs) to perform information extraction (IE) from natural language sources with or without user guidance. Unlike conventional approaches that rely on extensive labeled datasets or domain-specific training, Trallie enables the conversion of unstructured data into structured formats with minimal or no representative examples. The framework is designed with three key objectives: (i) reducing manual annotation by harnessing prompt-based zero-shot and few-shot capabilities of modern LLMs, (ii) flexibly parsing diverse document formats (i.e., HTML, PDF, TXT, and JSON), and (iii) improving accessibility for non-expert users by automatically inducing schemas from document collections, which can then be refined for extraction. We evaluate Trallie with open-weight LLMs on FDA 510(k) documents and on movie and university websites from SWDE. It outperforms previously reported systems when the target attributes are provided for text extraction and is competitive when it must discover attributes for the schema automatically. The project is available at https://github.com/PiSchool/trallie
