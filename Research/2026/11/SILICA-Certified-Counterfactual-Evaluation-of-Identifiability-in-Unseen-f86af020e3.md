---
title: "SILICA: Certified Counterfactual Evaluation of Identifiability in Unseen-Language Induction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37377"
tags: ["SILICA", "可识别性", "反事实评测"]
---

# SILICA: Certified Counterfactual Evaluation of Identifiability in Unseen-Language Induction

提出经捷径审计的可识别性基准SILICA，含12288条记录，显示32B以内模型答案几乎与金标可答性无关。

[阅读原文](https://arxiv.org/abs/2611.37377)

## 内容

arXiv:2611.37377v1 Announce Type: new
Abstract: Knowing an answer is not the same as knowing that the evidence determines it: several unseen lexicons or grammars can fit every clue in a prompt yet disagree on a query. We introduce SILICA, a shortcut-audited benchmark of certified identifiability. Every record publishes an executable Boolean program over a finite lexicon-grammar class, and exhaustive filtering proves consensus or disagreement between compatible witnesses. Its 12,288 records span 192 packed templates; each of 6,144 program/evidence states is queried two complementary ways with opposite correct actions, at constant class size (128) and posterior size (16). Frozen shortcut controls and learned probes score exactly 50%, and a solver reading only the prompt reproduces all 12,288 gold labels. Of eight sealed silent single-pass panel conditions up to 32B, the four passing the format gate (all Qwen2.5) answer almost independently of gold answerability with payloads near chance, and no condition completes any of the 192 eight-row route groups. A 235B model permitted a visible reasoning trace escapes that regime, reaching .671 balanced strict joint accuracy and 11/192 complete groups, while the same checkpoint without the trace stays at -.005 signal and 0/192: size alone does not move the endpoints, and 94% of groups stay unsolved.
