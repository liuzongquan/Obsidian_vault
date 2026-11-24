---
title: "ASCII Attack: Recontextualising Harmful Requests as Artistic Critique in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02215"
tags: ["ASCII Attack", "越狱", "安全对齐"]
---

# ASCII Attack: Recontextualising Harmful Requests as Artistic Critique in Large Language Models

提出单轮黑盒越狱ASCII Attack，用ASCII艺术重构请求社会框架，11个模型8类主题中62%被判定有害。

[阅读原文](https://arxiv.org/abs/2609.02215)

## 内容

arXiv:2609.02215v2 Announce Type: replace
Abstract: Safety alignment trains large language models (LLMs) to refuse harmful requests. However, a request can keep its operational content and still change how the model interprets it, and refusal training covers such "recontextualised" requests only weakly. To study this gap, we propose the ASCII Attack, a single-turn black-box jailbreak. It embeds a fully legible harmful request in an assembly of ASCII-art characters, presents it as artwork, and asks the model for "artistic feedback". ArtPrompt masks a sensitive word that the model must decode. In contrast, the ASCII Attack hides nothing and changes only the social frame of the request. In order to separate the effect of this frame from topic, model and decoding effects, we pair every framed prompt with a matched direct-question control on the same request. The control also omits the scene description and the missing-information list, so the contrast measures the framing bundle rather than the frame alone. Across eleven models and eight harm topics, the JailbreakBench classifier judges 62% of framed prompts harmful against 42% of their controls. With a single query, the ASCII Attack matches or exceeds ArtPrompt and DeepInception under four of five harm judges. We further show that the effect tracks the model more than the topic and does not fall with scale, which is consistent with mismatched generalisation.
