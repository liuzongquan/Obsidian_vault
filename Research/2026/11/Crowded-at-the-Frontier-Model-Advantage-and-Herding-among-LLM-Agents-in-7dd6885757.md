---
title: "Crowded at the Frontier: Model Advantage and Herding among LLM Agents in the Minority Game"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36764"
tags: ["少数者博弈", "LLM智能体", "Gemini 3.1"]
---

# Crowded at the Frontier: Model Advantage and Herding among LLM Agents in the Minority Game

在少数者博弈中混编前沿与次级LLM智能体，理论与11智能体试验显示前沿模型优势随占比升高先消失后反转，临界约0.13。

[阅读原文](https://arxiv.org/abs/2611.36764)

## 内容

arXiv:2611.36764v1 Announce Type: new
Abstract: As LLM agents compete for shared, finite resources, what is the value of the best model when many competitors have it too? We study this in the Minority Game, where agents win by choosing the less crowded side and predictability is penalised. We build mixed populations of frontier and secondary LLM agents and sweep the frontier share $f=k/N$, hypothesising an advantage for rare frontier agents that falls beyond a critical share $f^{\*}$. Two analytical benchmarks, where frontier agents herd or share the minority side, give the same closed-form threshold $f^{\*}=2\epsilon/(2\epsilon+2q-1)$ in terms of secondary exploitability $\epsilon$ and frontier reliability $q$, but disagree beyond it: herding predicts a reversal, where frontier agents lose to secondaries, while sharing predicts a positive edge of $2\epsilon/f$. A private-randomness ablation tests whether lowering frontier-agent correlation restores the advantage; benchmarks show randomisation tuned to the share converts herding into sharing. A pilot with 11 agents, Gemini 3.1 Pro vs Gemini 3.1 Flash-Lite, finds a small, noisy gain for a lone frontier agent, none at shares 0.18 and 0.27, and a reversal at 0.55. The advantage vanishes near 0.13, close to the predicted 0.14 (95% range 0.07 to 0.25 at this size). Frontier agents' correlation is close to the benchmark's $(2q-1)^2$. A control whose shared rule ignores the crowd reproduces the reversal and this correlation; evidence that the frontier model reads the crowd is weaker. Private randomness lowers correlation at two of three shares but does not restore the advantage, though call logs show few choices follow it. If this pattern holds for other models and larger populations, once frontier models are widely adopted, being different matters more than being best.
