---
title: "Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05236"
tags: ["LLM Agent", "弃权决策", "证据时效"]
---

# Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness

在五个工具域比较五种决策策略，检验Agent的弃权、验证与证据时效判断。

[阅读原文](https://arxiv.org/abs/2612.05236)

## 内容

arXiv:2612.05236v1 Announce Type: new
Abstract: Agents based on large language models (LLMs) that utilize tools must make a critical decision before taking any action: whether to act immediately, verify information first, seek clarification from the user, or abstain. This decision becomes more complex when previously verified evidence is no longer valid, requiring the agent to determine its validity through timestamps or event logs. We investigate this issue using two controlled test sets across five simulated tool-use domains. We compare five approaches: direct prompting, cautious prompting, self-review, always-verify, and a "checklist-and-rule" method. Five open-weight models were evaluated on both sets: Qwen2.5 (in 3B, 7B, 14B, and 32B-AWQ variants) and Mistral-Nemo 12B. The effectiveness of the checklist approach varies across models. Compared to direct prompting, the checklist leads to a significant increase in unsafe actions for the 3B and 7B models, whereas it results in a decrease for the Nemo model. For the 14B and 32B models, the shift is in the desired direction; however, on the compound benchmark, these differences are statistically inconclusive. The 32B model achieves the highest paired accuracy on the compound benchmark: no unsafe actions were observed across 144 non-ACT episodes, though this does not imply the complete absence of risk. Paired accuracy is 95.1%, with an average of 1.22 model invocations per episode. Removing the "evidence freshness" component from the checklist results in an 18.1 percentage-point drop in this model's paired accuracy, and the confidence interval for this difference does not include zero. Nevertheless, the outcome accuracy of the 32B model in single-factor stale-evidence scenarios is only 58.3%. The gold labels were determined by the author and have not been independently validated. Furthermore, the method was revised following an error analysis conducted on the development domains.
