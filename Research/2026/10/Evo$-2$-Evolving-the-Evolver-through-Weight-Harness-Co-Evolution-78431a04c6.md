---
title: "Evo$^2$: Evolving the Evolver through Weight-Harness Co-Evolution"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13025"
tags: ["Evo^2", "权重-Harness", "协同进化"]
---

# Evo$^2$: Evolving the Evolver through Weight-Harness Co-Evolution

提出Evo^2权重与harness协同进化框架，在Polyglot达82.1%、SWE-bench Verified达48.3%，优于最强基线。

[阅读原文](https://arxiv.org/abs/2610.13025)

## 内容

arXiv:2610.13025v1 Announce Type: new
Abstract: Self-evolving agents are increasingly used to improve language model systems without human intervention through either weight updates or harness improvements. Existing approaches typically pursue these directions separately: some methods update model weights using self-generated experience, while others rewrite the harness that defines how an agent uses prompts, tools, context, and execution feedback. However, these approaches overlook the relationship between model weights and the agent harness. To connect these processes and ensure effective and smooth agent self-evolving, we propose Evo$^2$, a framework for weight-harness co-evolution. For harness updates, we design a unified dual-role pipeline that a single policy serves as both a Proposer, which writes harness edits, and a Reflector, which diagnoses their effects and guides revision. For weight updates, harness modifications and their execution outcomes guide the training of both the Proposer and the Reflector. We further develop EvoTIDE, a training pipeline that recovers usable trajectories through edit extraction and prefix continuation, then combines SFT with interleaved GRPO across the two roles. Extensive experiments across three coding benchmarks demonstrate that Evo$^2$ significantly outperforms existing self-evolution methods. It achieves 82.1% on Polyglot and 48.3% on SWE-bench Verified, compared with 62.6% and 41.0% for the strongest baseline, respectively. We also show that the evolved harnesses transfer to different tasks without further evolution and rank first in cross-benchmark evaluations. Our dual-role harness improvement framework is also able to extend to self-evolution with proprietary models, improving a GPT-5-mini agent's performance from 24.4% to 48.3%. These results demonstrate the applicability of the framework Evo$^2$ across domains and its broad transferability across models and tasks.
