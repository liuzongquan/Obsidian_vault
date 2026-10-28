---
title: "LLM Code Smells: A Taxonomy and Detection Approach"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.22976"
tags: ["LLM代码异味", "静态检测", "SpecDetect4LLM"]
---

# LLM Code Smells: A Taxonomy and Detection Approach

提出九类LLM代码异味分类与检测工具，692个开源项目中73.5%存在异味。

[阅读原文](https://arxiv.org/abs/2605.22976)

## 内容

arXiv:2605.22976v2 Announce Type: replace-cross
Abstract: Large Language Models (LLMs) are increasingly integrated into software systems for diverse purposes, due to their versatility, flexibility, and ability to simulate human reasoning to some extent. However, poor integration of LLM inference in source code can undermine software system quality. Therefore, inadequate LLM integration coding practices must be documented to help developers mitigate such issues. Following our earlier work on LLM code smells, this paper consolidates and refines the concept by presenting a self-contained taxonomy and a catalog of nine LLM code smells. We also create SpecDetect4LLM, a static source code analysis tool for their detection, and conduct extensive empirical evaluations of its detection effectiveness (precision and recall) as well as the prevalence of LLM code smells across 692 open-source software projects (171,194 source files). Our results show that LLM code smells affect 73.5% of the analyzed systems, with a detection precision of 91.3% and a recall of 71.8%.
