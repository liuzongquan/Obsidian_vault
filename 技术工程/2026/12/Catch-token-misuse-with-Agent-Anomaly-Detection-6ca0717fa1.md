---
title: "Catch token misuse with Agent Anomaly Detection"
source: "Google Developers Blog"
category: "技术工程"
score: 85
published: ""
link: "https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/"
tags: ["Agent异常检测", "token滥用", "召回率76%"]
---

# Catch token misuse with Agent Anomaly Detection

Google推出Token滥用检测器，用统计与大模型两段式分析识别Agent令牌浪费，召回率从29%升至76%。

[阅读原文](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/)

## 内容

This post introduces the Token Misuse detector in Agent Anomaly Detection, designed to identify runaway AI agent token waste without flagging legitimate power users. It details three common abuse patterns—token spikes, recursive meta-summaries, and infinite loops—and explains how a two-stage statistical and LLM-based analysis pipeline separates intent from total token volume. Evaluation on simulated document-review traffic demonstrated recall increasing from 29% to 76% and precision reaching 98% with zero false positives on heavy, honest workflows.
