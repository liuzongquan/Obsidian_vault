---
title: "When Terminal-Agent Training Stalls: Demystifying Data Generation and Verification Challenge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02405"
tags: ["终端Agent", "奖励验证", "GRPO"]
---

# When Terminal-Agent Training Stalls: Demystifying Data Generation and Verification Challenge

分析终端Agent训练停滞问题，区分结构有效性、验证器忠实性、可解性与基础设施可靠性。

[阅读原文](https://arxiv.org/abs/2610.02405)

## 内容

arXiv:2610.02405v2 Announce Type: replace
Abstract: Automated terminal-agent training relies on generated environments and verifiers to turn open-ended interaction into reward. Yet a runnable Docker image and executable test suite do not guarantee that the resulting reward is faithful, informative, or even attributable to agent behavior. We present a pipeline that generates containerized terminal tasks and their executable verifiers, and use it to demystify failure modes in task generation and live-environment evaluation. Our analysis separates four requirements that are often conflated: structural validity, verifier faithfulness, policy solvability, and infrastructure reliability. In a GRPO training of Qwen3.5-9B, it overfits on a relatively easy dataset within 20 steps. Conversely, in a controlled Qwen3.5-9B comparison, adding hard tasks lowers mean rollout pass@2 from 81.3% to 20.6%, restoring informative failures without changing the training configuration. We further identify near-duplicate task generation, incomplete anti-shortcut safeguards, Dockerfile failures, asynchronous pass@k bias, and concurrency-induced environment errors as distinct threats to measurement. These findings should motivate the community for a terminal agent specific evaluation harness that pairs structural checks and rollout-derived solvability with extensive verifier audits.
