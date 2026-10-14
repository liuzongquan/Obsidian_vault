---
title: "Pin It on Anyone: Certified Targeted Displacement of Multi-Bit LLM Watermarks Without the Key"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18359"
tags: ["水印攻击", "定向替换", "多比特水印"]
---

# Pin It on Anyone: Certified Targeted Displacement of Multi-Bit LLM Watermarks Without the Key

提出无需密钥的定向水印替换攻击，可改写多比特LLM水印的账户标识。

[阅读原文](https://arxiv.org/abs/2610.18359)

## 内容

arXiv:2610.18359v1 Announce Type: cross
Abstract: Multi-bit watermarking embeds a message, typically an account identifier, into LLM output so that harmful text can be traced to its origin. We show an attack technique that allows to alter the watermarking message. This allows to, for example, exchange the embedded account ID to an arbitrary different one. The attacker mainly needs access to a few accounts for generating LLM output and model logits, but crucially not the secret key used to watermark. The attacker then rewrites the text, keeping its meaning, so that the watermarking message decoder recovers the watermarking message embedded by the attacker. We are, to our knowledge, the first to propose such an attack, which we call a targeted displacement. Theoretically, we present upper and lower bounds on the probability of our attack succeeding. This bound depends on the number of accounts the attacker has access to, the length of the message and some characteristics of the given text. Our attack can succeed whenever we can bound the ambiguity of the generated text well enough. Empirically, we test our attack technique against five watermarking methods and four LLMs. Attack success tracks our predicted bounds, allowing us to alter watermarking messages in almost all cases with high accuracy, given enough accounts. Our code can be found at https://github.com/Batorskq/PinIt.
