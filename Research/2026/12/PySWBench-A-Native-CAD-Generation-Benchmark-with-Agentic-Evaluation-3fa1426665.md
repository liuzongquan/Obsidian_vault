---
title: "PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40526"
tags: ["PySWBench", "CAD生成", "智能体评估"]
---

# PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation

发布原生CAD生成基准PySWBench，覆盖文生CAD、图生CAD及智能体评估。

[阅读原文](https://arxiv.org/abs/2611.40526)

## 内容

arXiv:2611.40526v1 Announce Type: new
Abstract: Large language models (LLMs) and agents can now generate CAD models from text descriptions and engineering drawings, making the assessment of their modeling capabilities increasingly important. Geometric similarity captures overall shape differences but reveals little about whether specific design requirements are met or where modeling errors arise. We introduce PySWBench, a native CAD benchmark for common mechanical parts, covering text-to-CAD, drawing-to-CAD, and within-family modification. Our data pipeline recovers modeling programs from SolidWorks parts and verifies the rebuilt models, while PySW provides tools for modeling and inspection. An evaluation agent combines programs, execution logs, and native models to check design requirements, assess six process dimensions, and trace error sources and their downstream effects. We evaluate seven LLMs on 150 parts and 40 modification tasks, alongside two models paired with two agent harnesses. All models achieve lower requirement satisfaction on drawings than on text, with requirement interpretation and dimension setting as shared weaknesses. Process analysis links some dimensional and contour errors to misunderstood requirements and shows how planning errors affect subsequent feature construction. Feedback-based revisions improve satisfaction, but gains depend on the model-harness pairing and can come with new errors. Against human annotations, our evaluator achieves accuracies of 99.35% and 93.67% on two test sets, with the lowest miss and false-alarm rates among the evaluated methods.
