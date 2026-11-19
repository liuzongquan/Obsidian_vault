---
title: "CXReasonAgent: Evidence-Grounded Diagnostic Reasoning Agent for Chest X-rays"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.23276"
tags: ["CXReasonAgent", "胸片", "证据推理"]
---

# CXReasonAgent: Evidence-Grounded Diagnostic Reasoning Agent for Chest X-rays

提出CXReasonAgent，用LLM调用临床诊断工具做有证据支撑的胸片推理，并发布1946段多轮对话基准CXReasonDial。

[阅读原文](https://arxiv.org/abs/2602.23276)

## 内容

arXiv:2602.23276v3 Announce Type: replace
Abstract: Chest X-ray plays a central role in thoracic diagnosis, and its interpretation inherently requires multi-step, evidence-grounded reasoning. However, large vision-language models (LVLMs) often generate plausible responses that are not faithfully grounded in diagnostic evidence and provide limited visual evidence for verification, while also requiring costly retraining to support new diagnostic tasks, limiting their reliability and adaptability in clinical settings. To address these limitations, we present CXReasonAgent, a diagnostic agent that integrates a large language model (LLM) with clinically grounded diagnostic tools to perform evidence-grounded diagnostic reasoning using image-derived diagnostic and visual evidence. To evaluate these capabilities, we introduce CXReasonDail, a multi-turn dialogue benchmark with 1,946 dialogues across 12 diagnostic tasks, and show that CXReasonAgent produces more faithfully grounded responses than LVLMs. These findings highlight the importance of integrating clinically grounded diagnostic tools to enable reliable and verifiable diagnostic reasoning. The demo is available \href{https://ttumyche.github.io/CXReasonAgent\_Demo/}{here}.
