---
title: "IFC-MCQ: Automatically Generating Multiple-Choice Benchmarks for Evaluating LLM Agents on IFC Data Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30533"
tags: ["IFC-MCQ", "多选题生成", "AEC"]
---

# IFC-MCQ: Automatically Generating Multiple-Choice Benchmarks for Evaluating LLM Agents on IFC Data Retrieval

从IFC文件自动生成多选题以做精确选项集评分，覆盖15类36子类并暴露类别相关失败模式与检索接口差异。

[阅读原文](https://arxiv.org/abs/2610.30533)

## 内容

arXiv:2610.30533v1 Announce Type: new
Abstract: Industry Foundation Classes (IFC), the standard for building information exchange in architecture, engineering, and construction (AEC), is increasingly queried through large language models (LLMs) using natural language. Evaluating these systems at scale is difficult because free-text answers require costly human or LLM-based review. We propose IFC-MCQ, a method that automatically generates multiple-choice benchmarks from IFC files for exact option-set grading. The taxonomy covers 15 categories and 36 subtypes across four groups, with answer keys derived from the file and distractors constructed from file-derived values or predefined rules. We applied IFC-MCQ to IFC models of varying sizes and modelling characteristics to assess generation coverage and evaluated two agentic configurations on selected models using tool- and code-based retrieval. The evaluation exposed category-specific failure modes and showed that performance can vary with the source IFC model and retrieval interface. IFC-MCQ enables scalable benchmarking of LLM-based IFC retrieval in AEC workflows.
