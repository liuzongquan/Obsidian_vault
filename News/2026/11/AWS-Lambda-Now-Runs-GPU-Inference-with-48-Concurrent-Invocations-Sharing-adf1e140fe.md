---
title: "AWS Lambda Now Runs GPU Inference with 48 Concurrent Invocations Sharing One Model per GPU"
source: "Infoq"
category: "News"
score: 81
published: "2026-11-22T14:27:00+08:00"
link: "https://www.infoq.com/news/2026/11/aws-lambda-gpu-managed-instances/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["AWS Lambda", "GPU推理", "48并发"]
---

# AWS Lambda Now Runs GPU Inference with 48 Concurrent Invocations Sharing One Model per GPU

AWS Lambda支持在EC2 G系列GPU实例跑推理，单GPU可共享48个并发调用，并内置vLLM镜像。

[阅读原文](https://www.infoq.com/news/2026/11/aws-lambda-gpu-managed-instances/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/aws-lambda-gpu-managed-instances/en/headerimage/generatedHeaderImage-1795178998128.jpg)

AWS Lambda now runs Event Functions on EC2 G-series GPU instances through Lambda Managed Instances, with up to 48 concurrent invocations sharing one model per GPU, vLLM and SGLang base images that need no handler code, and 90-minute asynchronous timeouts. Billing is the instance price plus a 9.75 percent fee; first hands-on tests report an eight-minute publish and no response streaming.

*By Steef-Jan Wiggers*
