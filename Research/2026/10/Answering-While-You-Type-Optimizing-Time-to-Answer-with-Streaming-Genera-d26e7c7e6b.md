---
title: "Answering While You Type: Optimizing Time-to-Answer with Streaming Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26296"
tags: ["流式生成", "首答延迟", "扩散LM"]
---

# Answering While You Type: Optimizing Time-to-Answer with Streaming Generation

提出流式生成解码范式，在请求尚未完成时即开始生成并随输入修订，以降低用户可见等待时间。

[阅读原文](https://arxiv.org/abs/2610.26296)

## 内容

arXiv:2610.26296v1 Announce Type: new
Abstract: Work on efficient large-language-model inference has concentrated almost entirely on reducing the cost of decoding once a request is complete. The quantity a user experiences, however, is the interval between submitting a request and receiving a usable response, and that interval can be shortened without making decoding itself faster. While a request is being composed it is already partially specified, yet conventional deployments begin no computation until submission. We propose and study streaming generation, a decoding regime in which the model begins producing a response from an incomplete request and revises it as the remaining input arrives, so that only a small residue of the answer remains to be computed once the request is submitted. We evaluate the regime on autoregressive and diffusion language models, characterise the conditions under which it reduces user-visible latency, and analyse the mechanism responsible.
