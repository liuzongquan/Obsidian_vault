---
title: "Beyond the Answer: Student-Conditioned Trace Construction for Reasoning Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23831"
tags: ["ReDiST", "推理蒸馏", "学生条件"]
---

# Beyond the Answer: Student-Conditioned Trace Construction for Reasoning Distillation

提出以学生自身尝试为起点构建推理轨迹并用学生匹配读者筛选，蒸馏后在问答基准上超过答案监督基线。

[阅读原文](https://arxiv.org/abs/2610.23831)

## 内容

arXiv:2610.23831v1 Announce Type: new
Abstract: A reasoning trace can accompany a correct answer without providing effective supervision for a particular student. We study how to construct traces that improve learning beyond answer-only supervision by considering both their intermediate content and their accessibility to the target learner. We introduce ReDiST, a student-conditioned trace-construction and distillation framework for evidence-rich reasoning. Starting from the student's own attempts, ReDiST revises answer-correct drafts against the supplied evidence and repairs unsuccessful drafts with additional guidance from the verified answer. A frozen student-matched reader screens and ranks original and edited candidates using answer recovery and verified-answer probability, given the question, evidence, and candidate trace. We distill the selected targets while balancing trace and final-answer supervision with an auxiliary answer loss. Construction and selection occur offline, and inference uses only the distilled student. Experiments on question-answering benchmarks show that ReDiST can improve both source-task and cross-benchmark performance over answer-only, original-trace, and the evaluated trace-selection and rewriting baselines. Across supervision recipes, performance rankings can differ between source and transfer benchmarks, highlighting the importance of evaluating trace teaching utility across distributions.
