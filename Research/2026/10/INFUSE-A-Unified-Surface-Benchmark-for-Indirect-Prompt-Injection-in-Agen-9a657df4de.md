---
title: "INFUSE: A Unified Surface Benchmark for Indirect Prompt Injection in Agentic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20776"
tags: ["INFUSE", "间接提示注入", "智能体安全"]
---

# INFUSE: A Unified Surface Benchmark for Indirect Prompt Injection in Agentic Systems

INFUSE基准含40个任务与56类攻击场景，测得平均攻击成功率19.6%。

[阅读原文](https://arxiv.org/abs/2610.20776)

## 内容

arXiv:2610.20776v1 Announce Type: cross
Abstract: LLM-based agents increasingly execute long-horizon, end-to-end workflows involving shell commands, code modification, dependency installation, and interaction with remote services. This growing autonomy expands their exposure to indirect prompt injection (IPI), where adversarial instructions embedded in external content are interpreted as legitimate task directives. Existing evaluations, however, often focus on isolated malicious strings, single-step tool calls, or narrowly scoped agent configurations. We introduce INFUSE, an end-to-end benchmark for evaluating IPI throughout the lifecycle of long-horizon agent workflows. INFUSE comprises 40 realistic tasks and a structured taxonomy of 56 attack scenarios spanning five threat categories. Attacks are injected through realistic interaction surfaces encountered during task execution, extending evaluation beyond attacks placed only in initial prompts or isolated tool interactions. We evaluate 19 LLMs from the GPT, Claude, Gemini, Llama, Gemma, and Qwen families, producing 41,824 adversarial trajectories (26,220 without defenses) and 720 benign reference runs. Across the benchmark, mean attack success reaches 19.6% under LLM-based evaluation and 15.4% under heuristic verification, with per-model ASR-L ranging from 3.2% to 41.9%. Existing guard models provide limited protection, while prompt-level instructional hardening reduces mean attack success from 58.2% to 14.3%, revealing substantial but model-dependent security-utility trade-offs. Our code is available at https://github.com/judydnguyen/infuse.
