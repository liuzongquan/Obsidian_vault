---
title: "OpinionGPT: Modelling Explicit Biases in Instruction-Tuned LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2309.03876"
tags: ["OpinionGPT", "指令微调", "偏差透明"]
---

# OpinionGPT: Modelling Explicit Biases in Instruction-Tuned LLMs

展示OpinionGPT网页演示，用11类人口属性文本微调模型并并排呈现不同偏差视角的回答。

[阅读原文](https://arxiv.org/abs/2309.03876)

## 内容

arXiv:2309.03876v2 Announce Type: replace-cross
Abstract: Instruction-tuned Large Language Models (LLMs) have recently showcased remarkable ability to generate fitting responses to natural language instructions. However, an open research question concerns the inherent biases of trained models and their responses. For instance, if the data used to tune an LLM is dominantly written by persons with a specific political bias, we might expect generated answers to share this bias. Current research work seeks to de-bias such models, or suppress potentially biased answers. With this demonstration, we take a different view on biases in instruction-tuning: Rather than aiming to suppress them, we aim to make them explicit and transparent. To this end, we present OpinionGPT, a web demo in which users can ask questions and select all biases they wish to investigate. The demo will answer this question using a model fine-tuned on text representing each of the selected biases, allowing side-by-side comparison. To train the underlying model, we identified 11 different biases (political, geographic, gender, age) and derived an instruction-tuning corpus in which each answer was written by members of one of these demographics. This paper presents OpinionGPT, illustrates how we trained the bias-aware model and showcases the web application (available at https://opiniongpt.informatik.hu-berlin.de).
