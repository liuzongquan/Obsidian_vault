---
title: "INCARBench: A Benchmark for Scientific Configuration in VASP INCAR by Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.23571"
tags: ["INCARBench", "VASP", "LLM评测"]
---

# INCARBench: A Benchmark for Scientific Configuration in VASP INCAR by Large Language Models

发布VASP INCAR配置基准，评测19种模型配置发现语义准确率高但任务关键正确率明显偏低。

[阅读原文](https://arxiv.org/abs/2606.23571)

## 内容

arXiv:2606.23571v2 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly being integrated into first-principles computational workflows, yet their ability to configure scientific calculations remains poorly understood. Here, we introduce INCARBench, a benchmark for evaluating LLMs on input configuration for the Vienna Ab initio Simulation Package (VASP) through both configuration generation and repair tasks. Evaluating 19 model configurations reveals substantial capability differences among current frontier models. While several models achieve high semantic and policy accuracy, task-critical correctness remains substantially lower, demonstrating that parameter-level correctness does not necessarily imply scientifically valid configurations. Failure analysis shows that errors concentrate in physically coupled settings involving DFT+$U$, magnetism, and correlated materials, where multiple constraints must be satisfied simultaneously. Repair evaluation further reveals that correcting incorrect settings and preserving already-valid configurations are distinct capabilities, with configuration preservation remaining a major challenge. These findings establish scientific configuration as a measurable capability of large language models and provide a foundation for developing more reliable AI systems for computational materials science.
