---
title: "DRIFT: A Residual Flow Adapter for Decoding Continuous Outputs in Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.05758"
tags: ["DRIFT", "残差流匹配", "VLM连续输出"]
---

# DRIFT: A Residual Flow Adapter for Decoding Continuous Outputs in Vision-Language Models

提出DRIFT以流匹配精化基预测器残差，使预训练VLM适配连续输出任务。

[阅读原文](https://arxiv.org/abs/2606.05758)

## 内容

arXiv:2606.05758v2 Announce Type: replace-cross
Abstract: Many modern vision-language models (VLMs) build on autoregressive decoding of discrete tokens. While text-based output interfaces enable scalable pretraining and strong zero-shot generalization across diverse tasks, they are poorly suited for problems that require precise continuous outputs, such as localizing temporal boundaries of events or generating robotic control actions. To address this challenge, we propose DRIFT, a general framework for adapting pretrained VLMs to continuous decoding tasks. DRIFT combines a base predictor, which provides a coarse estimate of the target output, with a generative refinement module based on flow matching that iteratively improves the prediction. This residual formulation transforms the generative modeling problem from learning a global output distribution to modeling a localized residual distribution around a strong prior, substantially simplifying optimization. We evaluate DRIFT on both perception and planning tasks, including visual grounding and robotic control. Across multiple tasks and architectures spanning MLLMs, VLAs, and WAMs, DRIFT consistently outperforms a strong set of regression- and generative-based solutions.
