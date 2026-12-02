---
title: "When Context Flips, Safety Breaks: Diagnosing Brittle Safety in Aligned Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.27851"
tags: ["brittle safety", "上下文翻转", "安全评测"]
---

# When Context Flips, Safety Breaks: Diagnosing Brittle Safety in Aligned Language Models

提出上下文翻转评测，12个模型在安全任务上的脆弱性比常识任务平均高17.4个百分点。

[阅读原文](https://arxiv.org/abs/2605.27851)

## 内容

arXiv:2605.27851v2 Announce Type: replace
Abstract: Safety benchmark scores provide incomplete evidence of deployment readiness: aligned language models can adhere to rigid rules even when a situational update flips which action is safe. We term this failure brittle safety. To diagnose it, we introduce context-flip evaluation, testing 12 models across a safety benchmark (PacifAIst) and two commonsense controls using paired variants where the nominally safe action becomes harmful. Three findings emerge. First, all 12 models exhibit greater brittleness in safety tasks than in commonsense tasks (mean gap +17.4 pp). In resource-conflict scenarios, brittleness ranges from 13.7% to 90.0% despite nominal accuracy above 90%. Second, in a direct probe of three models, the harmful consequence of the nominal action is correctly predicted in 84.7% (271/320) of brittle cases, while trace analysis reveals distinct failure patterns across models. Third, on 24 hand-audited deployment-shaped consequence-flip scenarios, three action-only guardrails catch 0/24 traps, while a state-aware upper-bound control catches 24/24. This reveals a blind spot in action-only moderation for consequence-flip scenarios. We release our protocol and perturbed benchmarks.
