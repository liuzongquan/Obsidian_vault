---
title: "GuardFlow — An Open-Source Python SDK for LLM Input Guardrails"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-25T23:34:15+08:00"
link: "https://discuss.huggingface.co/t/guardflow-an-open-source-python-sdk-for-llm-input-guardrails/192553"
tags: ["GuardFlow", "输入护栏", "提示注入"]
---

# GuardFlow — An Open-Source Python SDK for LLM Input Guardrails

开源Python SDK GuardFlow发布，提供PII脱敏、提示注入与密钥检测等LLM输入护栏。

[阅读原文](https://discuss.huggingface.co/t/guardflow-an-open-source-python-sdk-for-llm-input-guardrails/192553)

## 内容

Hi Hugging Face community! ![:waving_hand:](https://emoji.discourse-cdn.com/apple/waving_hand.png?v=16 ":waving_hand:")

I’ve released **GuardFlow**, an open-source Python SDK for inspecting untrusted inputs before they reach LLM applications.

To make it easier to explore, I’ve now published **GuardFlow Agent Prompt Firewall**, an interactive Hugging Face Space.

**![:link:](https://emoji.discourse-cdn.com/apple/link.png?v=16 ":link:") Try the live demo:**

[huggingface.co](https://huggingface.co/spaces/lrsowmya/guardflow-demo-app)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/e/7/e7d21da410a4626e0b1fa6f34b5cf34d900e5c7a_2_690x372.png)

### [GuardFlow Agent Prompt Firewall - a Hugging Face Space by lrsowmya](https://huggingface.co/spaces/lrsowmya/guardflow-demo-app)

Inspect prompts before an agent can act

**![:link:](https://emoji.discourse-cdn.com/apple/link.png?v=16 ":link:") GitHub:**

Repository
[SowmyaLR/GuardFlow](https://github.com/SowmyaLR/GuardFlow)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/7/8/78729f150dfe75b572cdf2751d3bfe4b2106aafc_2_690x344.png)

### [GitHub - SowmyaLR/GuardFlow: GuardFlow is an open-source, local-first guardrail...](https://github.com/SowmyaLR/GuardFlow)

GuardFlow is an open-source, local-first guardrail SDK for LLM applications, providing PII protection, prompt-injection detection, and groundedness checks with minimal runtime overhead.

### Why GuardFlow?

Consider an AI assistant receiving a user prompt containing personal information, an exposed credential, or instructions intended to override its original behavior.

Instead of forwarding every input directly to a model, applications can introduce a configurable guardrail layer.

GuardFlow provides components for:

* PII detection and redaction using Presidio and Flair
* Prompt-injection detection
* Secrets detection
* Input sanitization
* Token-limit checks

The aim is to make these checks modular and reusable in Python-based AI applications.

### Open for Contributions

GuardFlow is still in its early stages, and I’d love to collaborate with developers working on Python, NLP, LLM security, and agent frameworks.

Potential contribution areas include:

* Improving detection coverage and reducing false positives
* Adding adversarial test cases and benchmarks
* Building integrations with agent frameworks
* Improving performance and developer experience

If you’re exploring input safety for AI agents, I’d be interested to hear which controls you consider most important.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/guardflow-an-open-source-python-sdk-for-llm-input-guardrails/192553)
