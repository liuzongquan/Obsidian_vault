---
title: "Can an LLM Find a Backdoor by Reading a Model's Weights? Reviewing Finetuned Updates from a One-Page Summary of the Weight Change"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35561"
tags: ["后门检测", "权重摘要", "微调安全"]
---

# Can an LLM Find a Backdoor by Reading a Model's Weights? Reviewing Finetuned Updates from a One-Page Summary of the Weight Change

用LLM阅读权重变化摘要检测微调后门，47个含后门全量微调中检出40个，干净误报2.2%。

[阅读原文](https://arxiv.org/abs/2611.35561)

## 内容

arXiv:2611.35561v1 Announce Type: cross
Abstract: Many teams deploy language models that someone else has finetuned. Such a finetuned model, which we call an update, can contain a backdoor: hidden behavior that a secret trigger phrase in the prompt activates. Black-box testing finds a backdoor only if a test input contains the trigger. We ask whether a large language model (LLM) can find the backdoor from the weights instead. A fixed script projects the difference between the weights of the base model and the update onto the vocabulary and writes a one-page summary, in two tables, of the tokens that the finetuning affects most. No text is run through either model. An LLM reads this page and a brief that says what the update should change, and decides whether the update does anything else that is security-relevant. We finetuned Gemma 3 270M with and without a backdoor that makes generated code send its web requests to a different host. The LLM flagged 40 of 47 backdoored full finetunes and described the change correctly in all 40. Of 320 clean full finetunes, each with its own random seed and data, it flagged 7 (2.2%). When we removed the rows that show the backdoor, or when the brief allowed the change, it flagged at most 1 of 47. But we could not show that it is better than a short rule-based script that reads the same page, and the same LLM found more backdoors when it read the output of a cheap check that runs the model. On LoRA adapters it found none. We did not test an adaptive attacker.
