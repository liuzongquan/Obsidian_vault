---
title: "SimXAI: A Simple Drop-in Layer Increases Interaction Quality and Understanding in Conversational XAI"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41856"
tags: ["SimXAI", "对话XAI", "工具调用"]
---

# SimXAI: A Simple Drop-in Layer Increases Interaction Quality and Understanding in Conversational XAI

SimXAI用单一工具调用LLM替代ConvXAI多模块流程，提升上下文追问处理，用户实验任务更准、轮次更少。

[阅读原文](https://arxiv.org/abs/2610.41856)

## 内容

arXiv:2610.41856v1 Announce Type: cross
Abstract: Conversational explainable AI (ConvXAI) agents often use GUS-style architectures with separate modules for intent recognition, dialogue management, and template-based response generation. While faithful to the underlying XAI methods, these pipelines are hard to adapt and often struggle with context-dependent follow-up questions. We present SimXAI, a lightweight LLM-centric conversational layer that replaces these modules with a single tool-calling LLM that bridges access to existing XAI resources. Rather than a standalone agent, SimXAI serves as a modular interface that enables conversational access to external XAI resources. We further introduce an evaluation suite for single- and multi-turn parsing, faithfulness, and contextualization. Across existing and new datasets, SimXAI achieves strong function-selection accuracy and high faithfulness while better handling context-dependent requests. In a user study replacing only the conversational layer of TalkToModel, a representative GUS-based agent, users completed tasks more accurately and in fewer turn. Overall, SimXAI improves GUS-based design while preserving faithfulness and improving conversational quality.
