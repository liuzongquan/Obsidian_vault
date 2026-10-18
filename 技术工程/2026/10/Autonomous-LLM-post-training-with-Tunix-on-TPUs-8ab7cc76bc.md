---
title: "Autonomous LLM post-training with Tunix on TPUs"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/autonomous-llm-post-training-with-tunix-on-tpus/"
tags: ["autofinetune", "Tunix", "TPU后训练"]
---

# Autonomous LLM post-training with Tunix on TPUs

autofinetune用Agent自动完成SFT与GRPO后训练，在TPU上实现无人干预的调参与实验提交。

[阅读原文](https://developers.googleblog.com/autonomous-llm-post-training-with-tunix-on-tpus/)

## 内容

The "autofinetune" project introduces an autonomous research loop that fully automates LLM post-training workflows, including Supervised Fine-Tuning (SFT) and Reinforcement Learning via GRPO. By defining boundary conditions and evaluation metrics in a single Markdown specification, developers can deploy an AI agent to iteratively edit training scripts, launch experiments, and automatically commit verified hyperparameter optimizations to Git. Built on Google’s AI stack—including Tunix, Gemma, and Cloud TPUs—this framework eliminates manual tuning cycles, successfully demonstrating hands-off performance gains in both function calling and math reasoning models.
