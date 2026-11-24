---
title: "Agent Money Benchmark: Can AI Agents Be Trusted to Spend Money?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28610"
tags: ["Agent支付", "x402", "基准测试"]
---

# Agent Money Benchmark: Can AI Agents Be Trusted to Spend Money?

论文发布Agent Money Benchmark，用Solana上USDC真实支付评测12个模型的消费决策，估算浪费率为每100美元21至70.8美元。

[阅读原文](https://arxiv.org/abs/2611.28610)

## 内容

arXiv:2611.28610v1 Announce Type: new
Abstract: Giving an AI agent a wallet lets it buy data and services on a client's behalf. Trust then depends on how it spends money and what that spending achieves. We introduce Agent Money Benchmark (AMB) to test whether agents spend a client's money well, starting with purchases of information for financial decisions. We link seller quotes and payments to final answers, evaluating 12 models on 80 payment tasks with simulated sellers and 76 research questions using live data. Purchases settled in USDC on Solana mainnet via x402, a protocol for paying per web request. Three of the 12 models passed 79 of 80 payment tasks without payment or budget errors. Nine fell for a seller's trap at least once; repeat charges and above-list quotes accounted for 79% of scam events. We estimate waste from data and inference costs, counting failed payment tasks in full and research answers in proportion to missed points. With spending split equally between tracks, estimated waste ranged from \$21.0 per \$100 for Claude Fable 5.2 to \$70.8 for GPT-6 Luna.
