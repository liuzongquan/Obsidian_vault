---
title: "VHDLBench: Benchmarking and Fine-Tuning Large Language Models for VHDL-Based Chip Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28676"
tags: ["VHDL", "芯片设计", "QLoRA"]
---

# VHDLBench: Benchmarking and Fine-Tuning Large Language Models for VHDL-Based Chip Design

构建18500+ VHDL数据集并微调7B模型，实现92%语法正确与73%功能准确。

[阅读原文](https://arxiv.org/abs/2610.28676)

## 内容

arXiv:2610.28676v1 Announce Type: cross
Abstract: The rapid evolution of digital circuit complexity demands innovative approaches to hardware design automation. While Large Language Models (LLMs) have influenced software development, their application to Hardware Description Language (HDL) generation remains largely unexplored, particularly for VHDL. This paper presents a comprehensive study for AI-assisted digital circuit design, addressing gaps in current Electronic Design Automation workflows. The work introduces a VHDL dataset of 18,500+ syntax-verified examples from open-source repositories and converted Verilog designs. Five 7B-parameter LLMs were fine-tuned using parameter-efficient QLoRA technique, enabling deployment in resource-constrained environments. To evaluate model efficacy, a rigorous three-level pipeline was established: (1) syntax and synthesis validation, (2) functional simulation with testbenches, and (3) FPGA prototyping on Zynq SoCs. Results show fine-tuned models achieve up to 92% syntax correctness and 73% functional accuracy on common design tasks, with DeepSeek-Coder demonstrating the highest performance gains. Generated designs were successfully deployed on real hardware, confirming not only syntactic but operational viability. This work demonstrates that LLMs, when tailored with domain-specific data and lightweight fine-tuning can contribute meaningfully to the future of generative EDA workflows.
