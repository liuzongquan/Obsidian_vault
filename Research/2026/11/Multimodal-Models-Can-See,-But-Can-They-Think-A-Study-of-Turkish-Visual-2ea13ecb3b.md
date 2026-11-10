---
title: "Multimodal Models Can See, But Can They Think? A Study of Turkish Visual Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10831"
tags: ["视觉推理", "土耳其语", "多模态评估"]
---

# Multimodal Models Can See, But Can They Think? A Study of Turkish Visual Reasoning

研究评估土耳其语视觉推理，发现微调可能引发模型崩溃与推理链失效。

[阅读原文](https://arxiv.org/abs/2611.10831)

## 内容

arXiv:2611.10831v1 Announce Type: new
Abstract: Vision-Language Models have had massive leaps in recent years. Yet, when tested on high-level cognitive tasks like pattern completion, abstract logic, and relational reasoning, they still fall short. This limitation stems from the models' lack of ability to find out underlying rules and maintain constant intermediate steps, rather than merely deciding on the correct option. To research these shortcomings, this study analyzes visual reasoning performance throughout a multilingual evaluation framework encompassing the B\.ILSEM, MM-IQ, Visual Puzzles, and PuzzleVQA datasets. We evaluate various data mixing strategies and supervised fine-tuning (SFT) methods. We observed that a correct answer does not always mean the reasoning chain is valid. Because of this, we adopt an LLM-as-a-Judge approach to assess the quality of reasoning beyond final answer accuracy. Our experimental results reveal that baseline models often exhibit more stable reasoning compared to fine-tuned counterparts. Most importantly, we observe that SFT can lead to model collapse, manifesting as infinite text loops or empty outputs. The study concludes that current VLMs still struggle with abstract visual reasoning.
