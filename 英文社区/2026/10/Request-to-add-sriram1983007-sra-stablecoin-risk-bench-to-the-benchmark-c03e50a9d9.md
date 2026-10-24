---
title: "Request to add sriram1983007/sra-stablecoin-risk-bench to the benchmark allow-list"
source: "Hugging Face Forums"
category: "英文社区"
score: 66
published: "2026-10-24T17:02:35+08:00"
link: "https://discuss.huggingface.co/t/request-to-add-sriram1983007-sra-stablecoin-risk-bench-to-the-benchmark-allow-list/190963"
tags: ["stablecoin risk bench", "AI Agent支付", "评测数据集"]
---

# Request to add sriram1983007/sra-stablecoin-risk-bench to the benchmark allow-list

研究者申请将稳定币支付风控基准加入 Hugging Face 允许列表，含 risk_gate 与 dispute 两个任务。

[阅读原文](https://discuss.huggingface.co/t/request-to-add-sriram1983007-sra-stablecoin-risk-bench-to-the-benchmark-allow-list/190963)

## 内容

Hi Hugging Face team,

The Evaluation Results docs say to get in touch to add a dataset to the benchmark allow-list, so I’m asking here.

Dataset (eval.yaml is in the repo root): [sriram1983007/sra-stablecoin-risk-bench · Datasets at Hugging Face](https://huggingface.co/datasets/sriram1983007/sra-stablecoin-risk-bench)

What it measures: how a model handles stablecoin (USDC) payments made by AI agents. Two tasks, both with held-out test splits:

* risk\_gate (1,175 cases): approve, hold or reject a payment, given the policy, the payment request (treated as untrusted, including 69 prompt injections) and the results of verification tools.
* dispute (825 cases): choose the remedy that is actually possible given where the payment sits relative to settlement finality.

Setup:

* eval.yaml uses evaluation\_framework: inspect-ai, with configs eval\_risk\_gate and eval\_dispute, split test, a system-message solver with the task prompt, generate at temperature 0, and a pattern scorer on the decision or outcome field.
* The full scorer (macro-F1, unsafe approvals, wrongful refunds and denials) is score.py in the same repo.
* License CC-BY-4.0.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/request-to-add-sriram1983007-sra-stablecoin-risk-bench-to-the-benchmark-allow-list/190963)
