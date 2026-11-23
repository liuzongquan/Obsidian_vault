---
title: "Living off the Local Model: Abusing Browser-Embedded Language Models for Post-Exploitation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25086"
tags: ["Gemini Nano", "浏览器本地模型", "后渗透"]
---

# Living off the Local Model: Abusing Browser-Embedded Language Models for Post-Exploitation

演示仅用系统自带解释器驱动浏览器内置Gemini Nano，完成读凭据到窃取私钥的端到端模拟攻击。

[阅读原文](https://arxiv.org/abs/2611.25086)

## 内容

arXiv:2611.25086v2 Announce Type: replace-cross
Abstract: Browsers now ship local language models to ordinary endpoints. Google includes Gemini Nano in Chrome to enable productivity features such as summarization, with inference running entirely on the device. These browser-embedded models provide new living-off-the-land opportunities for attackers, each instance a potential post-exploitation engine already installed, signed by the vendor, and invisible to network monitoring. The Gemini model is multimodal, capable of processing files, analyzing screenshots, or conversing with an attacker. We show that it can be driven from the host using only interpreters that ship with the operating system and find that the one-time user-activation check before the model is downloaded is easily satisfied with a simulated click or bypassed entirely. We measure and report the current model's ability to identify credentials on the host, detect PII in email, classify images, and call custom tools. We combine these capabilities and use the model to carry out a simulated cyber operation: reading a password from a webcam image, unlocking an encrypted archive, triaging the contents, and staging a private key for exfiltration, end-to-end without user-interaction.
