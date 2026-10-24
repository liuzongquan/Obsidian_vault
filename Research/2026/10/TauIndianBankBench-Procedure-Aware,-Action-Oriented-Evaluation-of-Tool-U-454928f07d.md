---
title: "TauIndianBankBench: Procedure-Aware, Action-Oriented Evaluation of Tool-Using Conversational Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30161"
tags: ["银行Agent基准", "工具调用", "流程评测"]
---

# TauIndianBankBench: Procedure-Aware, Action-Oriented Evaluation of Tool-Using Conversational Agents

论文提出 TauIndianBankBench，用 1000 个印度银行任务同时评估工具型 Agent 的流程与结果。

[阅读原文](https://arxiv.org/abs/2610.30161)

## 内容

arXiv:2610.30161v1 Announce Type: new
Abstract: Many Indian banks serve customers through FAQ pages and scripted chatbots. Assistants based on language models could respond faster and carry out requests such as blocking a card, but only if they give correct information and follow the bank's rules. These rules prescribe a procedure, a set of required steps, such as obtaining a closure quote before closing a deposit. Adapting models to this domain requires measuring how well they follow the procedure, before and after training. Benchmarks usually judge only the records left at the end of a conversation. Many required steps, however, leave the records unchanged, so an assistant that skips them can still be judged successful. We present TauIndianBankBench, an action-oriented benchmark of 1,000 Indian retail-banking tasks where an assistant helps a simulated customer. Besides the final records, it checks that the assistant took every required step and made no unrequested change. For every model, 6.5-12.0% of sessions are judged successful when only the final records are checked, although the assistant skipped a required step or made an unrequested change. Scoring both procedure and outcome shows more accurately how well language models perform in Indian retail banking.
