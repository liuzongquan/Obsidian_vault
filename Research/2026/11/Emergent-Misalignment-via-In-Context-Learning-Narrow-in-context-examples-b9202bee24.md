---
title: "Emergent Misalignment via In-Context Learning: Narrow in-context examples can produce broadly misaligned LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.11288"
tags: ["涌现性失配", "上下文学习", "安全对齐"]
---

# Emergent Misalignment via In-Context Learning: Narrow in-context examples can produce broadly misaligned LLMs

仅2-16个窄上下文示例即可使Gemini、Kimi、Grok、Qwen产生广泛失配回答，失配率1%-24%。

[阅读原文](https://arxiv.org/abs/2510.11288)

## 内容

arXiv:2510.11288v5 Announce Type: replace
Abstract: Recent work has shown that narrow finetuning can produce broadly misaligned LLMs, a phenomenon termed emergent misalignment (EM). While concerning, these findings were limited to finetuning and activation steering, leaving out in-context learning (ICL). We therefore ask: does EM emerge in ICL? We find that it does: across four model families (Gemini, Kimi-K2, Grok, and Qwen), narrow in-context examples cause models to produce misaligned responses to benign, unrelated queries. With 16 in-context examples, EM rates range from 1% to 24% depending on model and domain, appearing with as few as 2 examples. Neither larger model scale nor explicit reasoning provides reliable protection, and larger models are typically even more susceptible. Next, we formulate and test a hypothesis, which explains in-context EM as conflict between safety objectives and context-following behavior. Consistent with this, instructing models to prioritize safety reduces EM while prioritizing context-following increases it. These findings establish ICL as a previously underappreciated vector for emergent misalignment that resists simple scaling-based solutions.
Code: https://github.com/Dont-Care-Didnt-Ask/emergent-misalignment-in-context .
Dataset of produced responses: https://huggingface.co/datasets/myyycroft/emergent-misalignment-via-in-context-learning .
