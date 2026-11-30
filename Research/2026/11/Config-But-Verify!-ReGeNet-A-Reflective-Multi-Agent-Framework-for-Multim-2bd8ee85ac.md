---
title: "Config But Verify! ReGeNet: A Reflective Multi-Agent Framework for Multimodal Intent-Based Networking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36629"
tags: ["ReGeNet", "意图网络", "多智能体"]
---

# Config But Verify! ReGeNet: A Reflective Multi-Agent Framework for Multimodal Intent-Based Networking

提出ReGeNet多智能体网络副驾，用自验证循环降低多模态意图网络配置错误。

[阅读原文](https://arxiv.org/abs/2611.36629)

## 内容

arXiv:2611.36629v1 Announce Type: cross
Abstract: Communication network engineering in enterprise environments is complex and error-prone, since configuration mistakes or overlooked topology changes can disrupt operations and introduce security risks. Automation research has mainly targeted textual, device-level configuration, giving less attention to topology updates. Recent intent-based networking (IBN) approaches use large language models (LLMs) to simplify network engineering, and best practice recommends automated verification to reduce erroneous or hallucinated outputs; existing verification mainly analyzes device configurations, overlooking topology-level intents needed for holistic frameworks. We introduce Reflective-GeNet (ReGeNet), a multi-agent network copilot with a self-verification loop that reduces LLM-induced errors, extending GeNet, a multimodal copilot interpreting device configurations and visual diagrams to modify networks per user intent. Experiments with nine LLMs on topology image interpretation show GPT-4.1-mini and o4-mini outperform vision-oriented LLMs; verification mainly benefits non-reasoning models, letting an efficient one match a costlier reasoning model, while reasoning models gain only marginally. Evaluations on a Cisco-inspired multimodal IBN benchmark from GNS3Vault certification-style exercises show ReGeNet improves reliability and trustworthiness, though these scenarios do not fully capture the scale, heterogeneity, and constraints of production networks. Beyond ReGeNet, this work contributes a failure taxonomy of multimodal LLM-based IBN systems and a scalability characterization of LLM topology understanding across networks of up to 750 nodes.
