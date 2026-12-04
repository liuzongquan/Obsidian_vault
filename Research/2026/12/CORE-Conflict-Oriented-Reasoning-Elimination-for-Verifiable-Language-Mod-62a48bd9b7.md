---
title: "CORE: Conflict-Oriented Reasoning Elimination for Verifiable Language-Model Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.39069"
tags: ["CORE", "冲突核", "回溯搜索"]
---

# CORE: Conflict-Oriented Reasoning Elimination for Verifiable Language-Model Search

提出CORE从验证器取冲突核并回跳到相关决策，验证器调用降35-40%，多任务成功率提升。

[阅读原文](https://arxiv.org/abs/2609.39069)

## 内容

arXiv:2609.39069v2 Announce Type: replace
Abstract: Test-time reasoning systems often respond to failure by restarting or revising the latest step, even when an earlier decision caused the error. We introduce CORE, a search controller that requests a certified conflict core from a verifier, backjumps to the latest decision in that core, and caches the conflict to avoid repeating it. Under sound verification, finite branching and depth, and exhaustive proposals, the uncapped search is complete and never prunes a valid solution. On 2,000 planted graph-coloring instances with matched proposals and an exact verifier, CORE reduces median verifier calls by 39.8% at 30 variables and 35.0% at 36 variables relative to chronological repair; caching further improves on backjumping alone. Across five reasoning tasks, CORE achieves 75.9% mean success with Qwen2.5-7B-Instruct and 84.2% with Qwen3-8B, compared with 72.5% and 81.8% for Tree of Thoughts. It also uses fewer verifier calls and generated tokens on both backbones. These results show the value of using certified failure explanations to direct language-model search.
