---
title: "Recursa: Toward Recursively Self-Improving Foundation Model Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04035"
tags: ["Recursa", "递归自我改进", "知识库"]
---

# Recursa: Toward Recursively Self-Improving Foundation Model Systems

提出Recursa系统让基础模型从自身体验学习，Firm Knowledge全通过率从30%升至55%。

[阅读原文](https://arxiv.org/abs/2611.04035)

## 内容

arXiv:2611.04035v1 Announce Type: new
Abstract: Foundation models in changing environments can encounter unfamiliar domain knowledge that their original training did not cover. However, new domains rarely provide large amounts of expert-created training data or reliable supervisory signals for further training. We introduce Recursa, a foundation model system that adapts to new domains by learning from its own experience without human experts or a stronger teacher model. Recursa uses a knowledge repository to store what it learns: domain-specific skills and instructions on when to apply them, along with memories of past task experiences and reflections on what to improve. Recursa bootstraps the repository from domain materials and then refines it through recursive self-improvement. It uses parallel learners to execute tasks and synthesize local improvements, then validates and merges the improvements into the knowledge repository. On Harvey LAB's Firm Knowledge benchmark, Recursa raises the all-pass rate on held-out test tasks from 30.0% to 55.0% with DeepSeek-V4.1-Flash and from 35.0% to 46.0% with Qwen3.8-Flash.
