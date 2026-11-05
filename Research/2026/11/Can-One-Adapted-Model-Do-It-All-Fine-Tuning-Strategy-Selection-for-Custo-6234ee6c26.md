---
title: "Can One Adapted Model Do It All? Fine-Tuning Strategy Selection for Customer Support LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.27262"
tags: ["客服LLM", "多任务微调", "LoRA"]
---

# Can One Adapted Model Do It All? Fine-Tuning Strategy Selection for Customer Support LLMs

在13个模型和8个客服数据集上比较微调策略，发现多任务全量微调是最稳健默认方案。

[阅读原文](https://arxiv.org/abs/2609.27262)

## 内容

arXiv:2609.27262v2 Announce Type: replace
Abstract: Production customer-support systems often require LLMs to support multiple skills, such as intent classification, question answering, summarization, or tool-use decisions. A central deployment question is whether these skills should be handled by separate task-specialist models or by a single model trained through multi-task training, sequential updates, or model merging. We study this question using thirteen models spanning five families (Qwen3, Qwen3.5, Gemma-3, Llama-3.1, and Mistral) from 0.6B to 32B parameters across eight customer-support datasets, spanning four public and four proprietary datasets with approximately 74.5k training and 8.7k evaluation samples. Under a fixed training protocol, we train more than 200 checkpoints. Our experiments reveal that multi-task full fine-tuning is the strongest operational default at every model size we test. Specialist models are strong on their target tasks but often degrade sharply off-task, making reliable routing important. Sequential Low-Rank Adaptation (LoRA) preserves earlier skills better than sequential full fine-tuning, while merging a specialist with its base model improves off-task robustness with limited same-task loss for larger models. We conclude with practical guidelines for selecting fine-tuning strategies in real-world settings.
