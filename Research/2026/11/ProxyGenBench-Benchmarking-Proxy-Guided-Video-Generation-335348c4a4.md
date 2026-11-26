---
title: "ProxyGenBench: Benchmarking Proxy-Guided Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34457"
tags: ["视频生成", "代理控制", "ProxyGenBench"]
---

# ProxyGenBench: Benchmarking Proxy-Guided Video Generation

发布ProxyGenBench，用312个案例评测代理引导视频生成的结构保持与多模态绑定能力。

[阅读原文](https://arxiv.org/abs/2611.34457)

## 内容

arXiv:2611.34457v1 Announce Type: cross
Abstract: Recent video generators produce realistic videos, yet controlling how scenes unfold remains challenging. Structural proxies, such as animated 3D blockouts, guide generation by specifying scene layout, motion, camera behavior, and event order. However, these coarse inputs leave details unspecified and may contain artifacts that should not be reproduced. Successful proxy-guided generation must therefore Preserve intended structure, Complete missing content and correct proxy artifacts, and Bind text, image, and audio conditions to the right entities and events. We introduce ProxyGenBench to study these interacting requirements, with 312 evaluation cases from 60 scenes across three scene tasks and controlled variations in proxy fidelity, text detail, and multimodal inputs. We evaluate five video generators using verified, case-specific checklists. Experiments show that proxies improve spatiotemporal control, but greater proxy detail can coincide with poorer completion, while strong structural adherence does not ensure correct binding.
