---
title: "Look Before You Restore: Learning to Predict Before Acting for Agentic Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20384"
tags: ["PreActIR", "图像修复", "世界模型预测"]
---

# Look Before You Restore: Learning to Predict Before Acting for Agentic Image Restoration

提出执行前预测工具后果的PreActIR智能体修复框架，真实工具调用减少42.5%、被拒调用减少63.4%，Y-PSNR提升0.92dB。

[阅读原文](https://arxiv.org/abs/2610.20384)

## 内容

arXiv:2610.20384v1 Announce Type: new
Abstract: Agents for mixed-degradation image restoration typically learn what a tool does to an image only after running it: failed calls waste computation and harmful outputs go unnoticed until too late. We propose PreActIR, an agentic restoration framework that predicts tool consequences before execution. For each candidate tool, a tool-conditioned world model forecasts changes in residual degradation, image quality, and fidelity, together with the risk of harm and the uncertainty of the prediction. The agent executes the top-ranked candidate, and an independent verifier commits or rolls back its output before the agent replans from the observed state. PreActIR also audits whether performance is limited by the selector or by the candidate space, and studies targeted tool adaptation as a controlled way to expand that space. In a controlled evaluation that fixes the candidate pool, verifier, and budget and employs reference-annotated degradation states, PreActIR uses 42.5% fewer real tool calls and 63.4% fewer rejected calls than reactive, execute-then-evaluate trial and error, while improving Y-PSNR by 0.92 dB.
