---
title: "Evading Data Contamination Detection for Language Models is (too) Easy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2402.02823"
tags: ["数据污染检测", "基准污染", "规避攻击"]
---

# Evading Data Contamination Detection for Language Models is (too) Easy

分析现有基准数据污染检测方法的假设漏洞，指出恶意提供方通过改写受污染数据即可显著抬高分数且完全规避现有检测。

[阅读原文](https://arxiv.org/abs/2402.02823)

## 内容

arXiv:2402.02823v3 Announce Type: replace-cross
Abstract: The benchmark performance of large language models (LLMs) has a high impact on their popularity and is thus of great importance to many model providers. However, the reliability of such benchmark scores as a measure of model quality gets compromised if the model is contaminated with benchmark data. While recent contamination detection methods try to address this issue, they overlook the possibility of deliberate contamination by malicious model providers aiming to evade detection. We propose a categorization of model providers based on their (de)contamination practices and argue that malicious contamination is of crucial importance as it casts doubt on the reliability of public benchmarks. To study this issue more rigorously, we analyze current contamination detection methods based on their assumptions. This analysis reveals a vulnerability in existing approaches: they do not account for rephrased benchmark data used during training by malicious actors. We demonstrate how exploiting this gap can result in significantly inflated benchmark scores while completely evading current detection methods.
