---
title: "Do More Agents Help? Evaluating Accuracy and Cost in LLM Multi-Agent Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.05670"
tags: ["BenchAgent", "多智能体成本", "EvoAgent"]
---

# Do More Agents Help? Evaluating Accuracy and Cost in LLM Multi-Agent Workflows

提出BenchAgent统一框架，比较六种多智能体工作流与单智能体在准确率和token消耗上的差异。

[阅读原文](https://arxiv.org/abs/2606.05670)

## 内容

arXiv:2606.05670v2 Announce Type: replace
Abstract: Choosing whether to replace a single-agent controller requires evidence on both task performance and inference expenditure. We present BenchAgent, a shared evaluation framework, and compare six multi-agent workflow configurations against its single-agent reference, BenchAgent Core, across ten reasoning, coding, and tool-use benchmarks. All configurations use GPT-4.1 and common tool and scoring interfaces; Core executions share the same step limits. We measure accuracy and recorded token use over three runs on fixed task sets, with 3,302 instances per configuration per run. EvoAgent reaches 79.70% mean pooled accuracy versus 76.65% for Core and exceeds Core in all three runs; the other five MAS trail by 1.71-8.76 percentage points. LLM-Debate gains 9.67 points on HumanEval but loses 1.96 points in pooled accuracy while consuming 1.39 times the tokens of Core. ChatEval gains 22.25 points on IFEval but trails Core in pooled accuracy with 4.34 times its token consumption. The broad comparison and targeted analyses of retained responses provide evidence for workflow selection and identify answer preservation and resource allocation as directions for subsequent multi-agent optimization.
