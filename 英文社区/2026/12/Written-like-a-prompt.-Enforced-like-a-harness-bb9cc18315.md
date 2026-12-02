---
title: "Written like a prompt. Enforced like a harness"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-12-02T15:16:59+08:00"
link: "https://discuss.huggingface.co/t/written-like-a-prompt-enforced-like-a-harness/192966"
tags: ["Agent护栏", "执行前置检查"]
---

# Written like a prompt. Enforced like a harness

开发者发布execution-state-preflight工具，在AI执行前校验条件并留痕，称已在8个模型上运行超2000次。

[阅读原文](https://discuss.huggingface.co/t/written-like-a-prompt-enforced-like-a-harness/192966)

## 内容

Five months ago I posted [If unsure, ask. Never guess.](https://discuss.huggingface.co/t/if-unsure-ask-never-guess-ai-agent-pre-execution-checklist/176632) That checklist now runs.

**[execution-state-preflight](https://github.com/Jang-woo-AnnaSoft/execution-state-preflight)**

Write conditions in your own words. Code checks them right before the AI acts, and records why.

A tool’s conditions are its provider’s to declare, in documents that ship with the tool. Today they are written by whoever is nearest: an agent’s developer in a prompt, a governance team in a policy. When no one writes them, the model decides.

A provider’s work does not end at “this tool does X.” The provider sets the tool’s limits: when it must not run, when the user must approve, and what the user must be told. Writing nothing is on the record too.

Even when the user’s instruction or approval is wrong, the provider’s checklist stops the run and records why.

This does not make models hallucinate less. It keeps a made-up value from running unconfirmed.

Over 2,000 runs on eight models since October, across versions. What any version of this must do is in **Six rules**. The model does not decide.

The discussions on my earlier posts helped this a great deal. I’d welcome more, on improving it and on testing it.

Earlier posts:

* [Misalignment is not required for an agent to act without authorization](https://discuss.huggingface.co/t/misalignment-is-not-required-for-an-agent-to-act-without-authorization/180541)
* [We gave AI a trust we never gave people - The third axis, after capability and permission](https://discuss.huggingface.co/t/we-gave-ai-a-trust-we-never-gave-people-the-third-axis-after-capability-and-permission/183807)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/written-like-a-prompt-enforced-like-a-harness/192966)
