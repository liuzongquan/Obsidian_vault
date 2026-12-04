---
title: "Did It Actually Happen? Benchmarking Hallucinations in Instruction-Guided Procedural Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04816"
tags: ["EgoProof", "幻觉基准", "程序性视频"]
---

# Did It Actually Happen? Benchmarking Hallucinations in Instruction-Guided Procedural Video Understanding

发布EgoProof基准与依赖完备准确率指标，评测17个多模态模型，发现误导性指令可使指定错误选项选择率升42.9-81.3个百分点。

[阅读原文](https://arxiv.org/abs/2612.04816)

## 内容

arXiv:2612.04816v1 Announce Type: cross
Abstract: Multimodal large language models (MLLMs) are increasingly used to understand procedural activities from egocentric videos, often with the help of textual instructions. However, textual instructions may differ from what actually happens in the video, leading models to make claims that are not supported by visual evidence. Moreover, a correct final answer does not necessarily mean that the model has correctly understood the underlying actions. In this paper, we introduce EgoProof, a benchmark designed to investigate these failures in procedural video understanding. EgoProof contains 5,010 multiple-choice and 242 temporal-localization questions from three existing datasets: IMPACT, EgoOops, and HoloAssist. We evaluate models under four textual instruction conditions to measure how their predictions change when the accompanying instructions are neutral, helpful, or misleading. We further introduce Dependency-Complete Accuracy (DCA), which evaluates whether a model correctly answers not only a procedural question but also the underlying visual questions needed to support its answer. Our evaluation of 17 MLLMs reveals substantial weaknesses. Misleading instructions increase the selection of a designated incorrect answer by 42.9-81.3 percentage points (pp) compared to neutral instructions on questions initially answered correctly without instructions. Furthermore, seven hallucination mitigation configurations achieve at most 7.8% DCA under misleading instructions, showing that reducing susceptibility to misleading text does not necessarily improve the understanding of visual evidence. EgoProof provides a benchmark for evaluating both the reliability of procedural judgments and their consistency with the observed video evidence. Data, code, and evaluation tools are available at https://github.com/chen-psi/EgoProof.
