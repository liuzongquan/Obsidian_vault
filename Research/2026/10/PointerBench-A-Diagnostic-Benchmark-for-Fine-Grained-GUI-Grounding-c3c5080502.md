---
title: "PointerBench: A Diagnostic Benchmark for Fine-Grained GUI Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31274"
tags: ["PointerBench", "GUI定位", "多模态"]
---

# PointerBench: A Diagnostic Benchmark for Fine-Grained GUI Grounding

发布1500组截图指令的GUI定位诊断基准，前沿模型在长文档字符级定位上仅53.4%-69.6%。

[阅读原文](https://arxiv.org/abs/2610.31274)

## 内容

arXiv:2610.31274v1 Announce Type: new
Abstract: Multimodal Large Language Models have shown promising performance in computer-use tasks, from planning user workflows to grounding natural-language actions to precise UI targets. Existing end-to-end benchmarks primarily emphasize long-horizon task completion, while GUI grounding benchmarks remain focused on conventional controls and a limited set of professional interfaces. We introduce POINTERBENCH, a diagnostic suite of 1,500 screenshot-instruction pairs probing three complementary capabilities: thin sub-element identification and geometric grounding in spreadsheets (POINTERBENCH-Sheets), character-level grounding in long-text documents (POINTERBENCH-Text), and mixed GUI grounding across 100 professional applications (POINTERBENCH-Pro). We carefully curate each task with pixel-exact target geometry and evaluate both general-purpose multimodal models and 39 specialist GUI grounding configurations. We find text grounding to be the most challenging setting, with Claude Fable 5, GPT-5.6 Sol, and the leading native specialist UI-Venus-2-9B achieving 69.6%, 53.4%, and 25.8% success on POINTERBENCH-Text despite respective 83.2%, 77.7%, and 54.5% average success across POINTERBENCH. These results reveal substantial headroom in fine-grained GUI grounding across frontier and specialist models. We publicly release the benchmark and evaluation code at https://github.com/warmwindOS/pointerbench.
