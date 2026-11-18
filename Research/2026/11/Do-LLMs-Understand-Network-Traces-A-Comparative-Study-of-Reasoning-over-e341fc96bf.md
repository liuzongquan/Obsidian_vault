---
title: "Do LLMs Understand Network Traces? A Comparative Study of Reasoning over Raw and Filtered Traffic Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22575"
tags: ["网络流量分析", "LLM问答评估", "协议过滤"]
---

# Do LLMs Understand Network Traces? A Comparative Study of Reasoning over Raw and Filtered Traffic Data

提出可复现的问答式评测方法，用CICIDS2017真实流量对比LLM在原始与协议过滤表示上的解析能力，发现过滤显著降低提示开销并提升准确率。

[阅读原文](https://arxiv.org/abs/2611.22575)

## 内容

arXiv:2611.22575v1 Announce Type: cross
Abstract: The effective delivery and monitoring of ICT services rely heavily on network traffic analysis. However, interpreting complex packet captures remains a challenging task that requires substantial technical expertise. Large language models (LLMs) offer promising opportunities to automate network traffic in- vestigation, yet their reliability in packet-level field extraction and flow-level sequence reconstruction remains an open research question. This study proposes a reproducible, question-answering- based evaluation methodology to assess the capabilities of LLMs in network trace analysis. Using real-world benign traffic from the CICIDS2017 dataset, we evaluate multiple models against a human-generated ground truth, comparing their performance on raw textual traffic dumps and protocol-filtered representations. Model responses are assessed through an automated LLM- as-a-judge pipeline, validated against human evaluations. The results demonstrate that protocol filtering significantly reduces prompt overhead while improving answer accuracy by reducing incorrect responses. These findings highlight the importance of protocol-aware traffic filtering as an effective optimization for improving the efficiency and reliability of LLM-assisted network management.
