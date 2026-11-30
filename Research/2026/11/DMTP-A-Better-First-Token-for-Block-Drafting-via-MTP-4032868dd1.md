---
title: "DMTP: A Better First Token for Block Drafting via MTP"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37561"
tags: ["DMTP", "多token预测", "块草稿"]
---

# DMTP: A Better First Token for Block Drafting via MTP

提出DMTP，用原生MTP产出每块首token并注入隐状态给并行草稿器，长上下文接受长度提升最多35.64%，吞吐提升17.10%-23.75%。

[阅读原文](https://arxiv.org/abs/2611.37561)

## 内容

arXiv:2611.37561v1 Announce Type: new
Abstract: Speculative decoding accelerates Large Language Model (LLM) inference by verifying lightweight draft proposals in parallel. Parallel block drafters such as DFlash generate multiple candidates in a single pass, yet strict left-to-right verification discards the entire block whenever the first candidate is rejected. Conversely, native Multi-Token Prediction (MTP) modules trained alongside the target model offer strong first-token accuracy and out-of-distribution generalization, but incur serial latency when extended across multiple steps. To address these limitations, we introduce \textbf{DMTP}, a cooperative speculative decoding framework where native MTP initiates each block and DFlash generates the remaining continuation in parallel. Specifically, MTP proposes the first token and injects its hidden state into DFlash via a lightweight residual on that token's embedding to leverage extra predictive information from MTP. Conditioning parallel drafting on a concrete first token both inherits MTP's first-token accuracy and shifts the remaining block one step forward, making subsequent tokens easier to predict. Across short- and long-context benchmarks on Qwen3.6-27B, Qwen3.6-35B-A3B, and Qwen3.8-Next-120B, DMTP consistently outperforms DFlash and DFlash2 while surpassing Native MTP on nearly all workloads. It improves accepted length by up to 35.64\% over DFlash2 on long-context workloads and boosts workload-serving throughput over DFlash by 17.10\%--23.75\%. Moreover, DMTP is orthogonal to existing MTP and DFlash optimizations, with further gains from checkpoint adaptation and joint fine-tuning.
