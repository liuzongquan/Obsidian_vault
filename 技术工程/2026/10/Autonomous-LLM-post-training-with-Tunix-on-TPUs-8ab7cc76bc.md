---
title: "Autonomous LLM post-training with Tunix on TPUs"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/autonomous-llm-post-training-with-tunix-on-tpus/"
tags: ["autofinetune", "Tunix", "GRPO"]
---

# Autonomous LLM post-training with Tunix on TPUs

autofinetune项目用AI Agent自动完成SFT与GRPO后训练，基于Tunix、Gemma与TPU。

[阅读原文](https://developers.googleblog.com/autonomous-llm-post-training-with-tunix-on-tpus/)

## 内容

The "autofinetune" project introduces an autonomous research loop that fully automates LLM post-training workflows, including Supervised Fine-Tuning (SFT) and Reinforcement Learning via GRPO. By defining boundary conditions and evaluation metrics in a single Markdown specification, developers can deploy an AI agent to iteratively edit training scripts, launch experiments, and automatically commit verified hyperparameter optimizations to Git. Built on Google’s AI stack—including Tunix, Gemma, and Cloud TPUs—this framework eliminates manual tuning cycles, successfully demonstrating hands-off performance gains in both function calling and math reasoning models.
