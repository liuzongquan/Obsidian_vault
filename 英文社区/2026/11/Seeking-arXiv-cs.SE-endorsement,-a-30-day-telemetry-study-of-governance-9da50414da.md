---
title: "Seeking arXiv cs.SE endorsement, a 30-day telemetry study of governance cost in LLM coding agents"
source: "Hugging Face Forums"
category: "英文社区"
score: 74
published: "2026-11-18T16:12:41+08:00"
link: "https://discuss.huggingface.co/t/seeking-arxiv-cs-se-endorsement-a-30-day-telemetry-study-of-governance-cost-in-llm-coding-agents/192021"
tags: ["Agent治理成本", "Claude Code", "遥测研究"]
---

# Seeking arXiv cs.SE endorsement, a 30-day telemetry study of governance cost in LLM coding agents

独立研究者开展30天遥测研究，量化Claude Code的203个规则文件与289个钩子的治理开销，报告12160次注入及24%绕过率。

[阅读原文](https://discuss.huggingface.co/t/seeking-arxiv-cs-se-endorsement-a-30-day-telemetry-study-of-governance-cost-in-llm-coding-agents/192021)

## 内容

Hi everyone,

I’m an independent researcher preparing my first arXiv submission and I’m looking for an endorsement in **cs.SE (Software Engineering)** from an established author in that category.

**Paper.** Measuring the Cost of Agent Governance. A 30-Day Telemetry Study of a Rule-Heavy Coding-Agent Configuration (4 pages)

**What it is about.** Teams increasingly govern LLM coding agents with large sets of natural-language rules, lifecycle hooks and blocking guards, yet there is almost no data on what that governance costs or whether it works. I instrumented a single-operator production Claude Code setup (203 rule files, 289 lifecycle hooks) and recorded every rule injection, guard block and override for 30 days.

* 52 MB of rule text injected across 12,160 injections
* In one 13.3-hour session, 891 guard blocks and 211 overrides, a 24% bypass rate
* Injection cost is concentrated in two failure shapes, over-triggering and per-injection outliers
* A multi-model adversarial review method, plus a conservative and reversible pruning protocol

**Endorsement code.** 3GYUE7  
**Endorse link.** [Log in to arXiv | arXiv e-print repository](https://arxiv.org/auth/endorse?x=3GYUE7)

You can check whether you are eligible via “Which of the authors of this article can endorse?” on any of your own arXiv abstract pages. I’m happy to send the full PDF first so you can judge the paper before deciding. Just reply here or send me a message.

Thank you very much for your time.

Mirza Iqbal

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/seeking-arxiv-cs-se-endorsement-a-30-day-telemetry-study-of-governance-cost-in-llm-coding-agents/192021)
