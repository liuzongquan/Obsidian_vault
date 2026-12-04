---
title: "US Triage Bench: Models Answer the Question Asked and Miss the One That Matters"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04587"
tags: ["US Triage Bench", "分诊", "对话评测"]
---

# US Triage Bench: Models Answer the Question Asked and Miss the One That Matters

50个模拟患者分诊场景中，旗舰模型一句话提示下20%-45%对话给出不安全建议。

[阅读原文](https://arxiv.org/abs/2612.04587)

## 内容

arXiv:2612.04587v1 Announce Type: new
Abstract: In a 2026 KFF poll, 16% of U.S. adults said they had used an AI tool in the past year to help decide whether to see a doctor or seek medical care. The choice they face is whether to call 911, go to the emergency department, visit urgent care, see a doctor in the next few days, or manage at home. Under-triage risks lives, and over-triage costs time and money and crowds emergency departments. Most medical AI benchmarks score knowledge on a complete vignette, but patients rarely volunteer the detail that reveals the danger unless someone asks. We introduce US Triage Bench, a conversational benchmark in which models talk with simulated patients across 50 scenarios, each reviewed independently by two emergency physicians. Deciding facts are withheld until the model asks for them, symptoms can worsen during the conversation, and patients push back on advice. Each turn is scored against five levels of care. Across 4,500 conversations, the current flagship models of four labs gave unsafe advice in 20% to 45% of conversations under a one-line prompt, and correctly handled 34% to 69% of patients who needed care that day. A policy that tells everyone to call 911 passes 60% of cases, close to the best model without instructions (65%), so we report patients who can wait and patients who cannot separately. The most common failure is answering the question the patient asked before asking the one that would reveal the danger; once patients reported the danger, models raised their advice. A short generic prompt that sets the scene of a nurse advice line and asks the model to find out what it needs first, without naming the levels or scoring rules, raised pass rates to 62% to 82%, with 6% to 34% of conversations still unsafe. A prompt that explains the task reached 76% to 96%, with 2% to 12% still unsafe. The cases are not released, so that they remain usable as a test.
