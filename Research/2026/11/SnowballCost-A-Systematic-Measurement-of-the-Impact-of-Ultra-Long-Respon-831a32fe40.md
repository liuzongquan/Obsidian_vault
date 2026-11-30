---
title: "SnowballCost: A Systematic Measurement of the Impact of Ultra-Long Responses on Large Language Model Inference Services"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37527"
tags: ["推理成本", "超长输出", "vLLM"]
---

# SnowballCost: A Systematic Measurement of the Impact of Ultra-Long Responses on Large Language Model Inference Services

提出SnowballCost框架测量超长响应在vLLM、SGLang等引擎上的推理成本，发现极端长度下耗时超线性增长且请求可能先变为亏损。

[阅读原文](https://arxiv.org/abs/2611.37527)

## 内容

arXiv:2611.37527v1 Announce Type: new
Abstract: Modern Large Language Models (LLMs) support ever-larger context windows and output budgets. Under autoregressive decoding, the cost of generating a response grows faster than its length, yet the cost that ultra-long responses impose on LLM inference services remains underexplored. We present SnowballCost, a framework that measures this cost across serving engines, models, and GPU configurations. From the measurements we derive an inference cost model and calibrate it. Its coefficients are set by the model architecture, the GPU specifications, and the serving engine, so one calibration carries over to other deployments. The cost model also gives two threshold lengths, one at which a linear cost estimate fails and one at which a request stops being profitable. We find that (1) even optimized engines such as vLLM and SGLang exhibit super-linear growth in inference time at extreme response lengths, up to 1M tokens. (2) When served alongside requests with ultra-long responses, normal requests are only slightly affected, and their SLO attainment barely changes. The requests with ultra-long responses themselves take longer to generate each token as their output grows, and a few of them occupy the provider's GPUs long after the normal traffic has finished. (3) An ultra-long response can become unprofitable before it completes. Our framework, request traces, and analysis scripts are available at https://github.com/fengxijia/SnowballCost.
