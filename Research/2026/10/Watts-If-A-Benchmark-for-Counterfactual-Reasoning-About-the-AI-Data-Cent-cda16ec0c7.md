---
title: "Watts If? A Benchmark for Counterfactual Reasoning About the AI Data Center Buildout"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21397"
tags: ["DCBench-440", "反事实推理", "数据中心"]
---

# Watts If? A Benchmark for Counterfactual Reasoning About the AI Data Center Buildout

论文发布 DCBench-440 评估 LLM 对 AI 数据中心建设决策的反事实推理，生成式准确率 12.5%–71.5%，动作列举几乎全错。

[阅读原文](https://arxiv.org/abs/2610.21397)

## 内容

arXiv:2610.21397v1 Announce Type: new
Abstract: An AI data center is committed years before it draws a watt: a few discrete choices (grid or on-site gas, evaporative or dry cooling, which county to file in) fix its capital, water draw, and carbon path, and LLMs are now asked to help screen them with no test of whether they track what each commitment rules out. We introduce DCBench-440, with two arms reported separately: 200 generative questions over STRIPS worlds for five US deal archetypes, with search-verified gold answers and no tested shortcut above 12% on any question type, and 240 multiple-choice questions grounded in quoted site records, emission equations, and stated scenarios. Across open-weight deployments, accuracy spans 12.5-71.5% (generative) and 58.3-92.5% (multiple choice). One skill fails everywhere: asked to list every action available at a decision gate, no model exceeds 4.0% exact match. The strongest list 72-85% of the actions that would change the project's state but omit most permitted actions that change nothing; with those excused, the best exact match is still 24%. Code, data, and other materials are available upon request.
