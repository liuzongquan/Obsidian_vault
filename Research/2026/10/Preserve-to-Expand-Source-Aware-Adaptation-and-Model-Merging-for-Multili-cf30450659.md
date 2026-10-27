---
title: "Preserve to Expand: Source-Aware Adaptation and Model Merging for Multilingual LLM-Based ASR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35846"
tags: ["多语言ASR", "模型合并", "灾难遗忘"]
---

# Preserve to Expand: Source-Aware Adaptation and Model Merging for Multilingual LLM-Based ASR

研究连接器式语音LLM扩展到新语言时的源语言保持，发现仅目标微调与标准TIES合并严重遗忘，SSU-Wanda+TIES权衡最佳。

[阅读原文](https://arxiv.org/abs/2610.35846)

## 内容

arXiv:2610.35846v1 Announce Type: new
Abstract: Expanding multilingual ASR systems to new languages is challenging when adaptation must preserve previously supported languages without replaying source-language training data. We study this problem in connector-based Speech LLMs, where a trainable connector maps speech representations into a frozen large language model. We evaluate target-update construction and merging strategies for adapting the connector while preserving source-language performance. In single-target expansion, target-only fine-tuning and standard TIES merging learn new languages but cause severe source-language forgetting, while SSU-Wanda+TIES gives the best source-preserving trade-off. In multi-target expansion, update merging provides stable source retention, whereas recursive expansion can improve target adaptation under favorable orders but is highly order-sensitive. These results show that multilingual ASR expansion requires balancing target acquisition, source retention, and interactions among target-language updates.
