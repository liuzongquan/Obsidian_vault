---
title: "Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.26891"
tags: ["JAZ", "invoke原语", "智能体框架"]
---

# Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity

提出极简智能体框架JAZ，仅暴露单一LLM原语invoke与钩子，在长程记忆与持续自我改进工作流上以更低成本取得优于Letta/MemGPT与ACE的表现。

[阅读原文](https://arxiv.org/abs/2609.26891)

## 内容

arXiv:2609.26891v3 Announce Type: replace
Abstract: Modern language-model agents are built around the agent loop: the LLM is placed in an environment exposing a set of tools, and the LLM has full control over the workflow by alternating between tool calls and observing their output. However, certain capabilities such as long-term memory and self-improvement currently require specialized systems beyond the agent loop itself. We built an LLM agent framework, JAZ, to explore the extent to which a minimal harness that is little more than the agent loop itself can accomplish tasks these specialized systems are built for. JAZ exposes a single LLM-based primitive `invoke` and provides a set of built-in hooks that allow the programmer to apply constraints and perform monitoring. Generalizing existing code-mode agent loops, `invoke` is the simplest loop that satisfies two defining properties: (1) the LLM can write arbitrary executable code that can include recursive calls to `invoke`; (2) all inputs to `invoke` and the LLM's interaction history with the code environment are variables in the code environment, i.e., everything visible to the LLM can be accessed programmatically. We motivate our design from first principles, viewing `invoke` as a language primitive representing a function whose implementation is provided at runtime by an LLM every time it is called. To validate the design of our core `invoke` primitive, we evaluate `invoke` - with only prompting, no manually designed tools, harness, or external systems (e.g., memory or the file system) - on workflows traditionally implemented through specialized harnesses. On long-horizon workflows requiring recall far beyond the context window, JAZ `invoke` outperforms Letta/MemGPT at a fraction of its cost on the recall-heavy portion of StuLife. On continual self-improvement, JAZ `invoke` matches ACE at a fraction of its cost on AppWorld.
