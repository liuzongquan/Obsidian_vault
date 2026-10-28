---
title: "Physiognomy Revisited: How Vision-Language Models Encode Sensitive Attributes Through Image Transformation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35910"
tags: ["VLM偏见", "人脸变换", "敏感属性"]
---

# Physiognomy Revisited: How Vision-Language Models Encode Sensitive Attributes Through Image Transformation

研究显示VLM在按种族和性取向变换人脸时非确定性服从，并放大刻板印象。

[阅读原文](https://arxiv.org/abs/2610.35910)

## 内容

arXiv:2610.35910v1 Announce Type: cross
Abstract: Emergent generative AI technologies, while remarkably beneficial across several tasks and domains, can suffer from unforeseen vulnerabilities and difficult-to-anticipate failure modes. Such failure modes can disparately affect vulnerable communities. This paper investigates two well-known vision language models (VLMs) and inspects how these models encode protected identities while generating images. We show that when VLMs are requested to transform human face images to reflect race identities (e.g., Hispanic, Black, White, or Asian) and sexual orientation (e.g., gay or straight), VLMs often comply with such requests. We demonstrate that compliance (and refusal) is non-deterministic, group-sensitive, and generated images are statistically distinguishable, often accentuating deep-seated stereotypes. We further show that representation biases introduced during image generation can re-emerge in textual reasoning and characterization tasks. Finally, we show that this worrisome finding is not limited to racial identity or sexual orientation, image generation can perpetuate bias around criminality, raising concerning possibilities of AI-assisted profiling.
