---
title: "NORMCRAFT: Cultural Norm Generation for Context-Aware Language Model Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33726"
tags: ["NORMCRAFT", "文化对齐", "规范生成"]
---

# NORMCRAFT: Cultural Norm Generation for Context-Aware Language Model Alignment

提出NORMCRAFT框架解耦文化规范推断与回复生成，在SafeWorld上覆盖率与忠实度超SFT基线18.0和14.1个百分点。

[阅读原文](https://arxiv.org/abs/2611.33726)

## 内容

arXiv:2611.33726v1 Announce Type: new
Abstract: Cultural alignment requires large language models (LLMs) to infer often-implicit social norms from a scenario and its cultural context. Existing approaches typically adapt individual models or supply external cultural knowledge, while learning norm inference independently of downstream response generation remains underexplored. We introduce NORMCRAFT, a modular framework that decouples norm inference from response generation. Through norm-centric multi-view supervision, we train an LLM as a norm generator to recover shared norms from prospective, adherence, and violation scenarios without downstream response labels. The generated norms guide a separate, frozen LLM (the responder). With Qwen3.5-4B as the responder, NORMCRAFT outperforms prompting and supervised fine-tuning (SFT) baselines on four of five downstream metrics. On SafeWorld, its responses reflect the reference norms more often (Coverage) and more precisely (Faithfulness), exceeding Responder SFT by 18.0 and 14.1 percentage points, respectively. Direct norm evaluation also shows higher norm quality than the base and few-shot generators. The same trained generator improves cultural alignment on SafeWorld across fourteen frozen LLMs spanning five families and 0.8B to 27B parameters, with the largest gains for the smallest models.
