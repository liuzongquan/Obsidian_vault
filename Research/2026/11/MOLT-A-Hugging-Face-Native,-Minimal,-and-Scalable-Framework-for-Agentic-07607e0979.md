---
title: "MOLT: A Hugging Face-Native, Minimal, and Scalable Framework for Agentic Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.21653"
tags: ["MOLT", "Agentic RL", "Hugging Face"]
---

# MOLT: A Hugging Face-Native, Minimal, and Scalable Framework for Agentic Reinforcement Learning

发布Hugging Face原生、约9.2K行的开源Agentic RL框架MOLT，支持4B至753B模型异步训练。

[阅读原文](https://arxiv.org/abs/2607.21653)

## 内容

arXiv:2607.21653v4 Announce Type: replace-cross
Abstract: Agentic reinforcement learning (RL) research iterates quickly on agents, rewards, and learning algorithms, while policies have grown to hundreds of billions of parameters and beyond. Existing open frameworks force a choice: those that are easy to modify do not scale to the largest models, and those that scale rely on Megatron, which needs dedicated bridge code for every model family and several times more framework code. We present MOLT, an open-source framework built for research that is Hugging Face-native, minimal, and scalable. Its code is easy to modify: the entire RL path is approximately 9.2K lines of Python with one training backend and one rollout engine, so a researcher or an AI coding agent can read it in full and edit the code that actually runs. A Hugging Face checkpoint is loaded directly into a PyTorch FSDP2 trainer with tensor, expert, and context parallelism, so a new model family needs no bridge, and the same code scales from a 4B model to a 753B one. Existing OpenAI- and Anthropic-SDK agents are trained by redirecting their client, with automatic handling of agents that rewrite their own context; training is fully asynchronous; and trajectory data stay in a distributed object store. With MOLT, a 30B mixture-of-experts tool agent trains stably for 1,464 asynchronous updates, a visual computer-use agent improves on OSWorld, asynchronous training is 2.40 times faster than synchronous training, and pipeline throughput reaches 92% of a Megatron-based stack. Its trainer, NeMo AutoModel, trains models of one to 2.8 trillion parameters.
