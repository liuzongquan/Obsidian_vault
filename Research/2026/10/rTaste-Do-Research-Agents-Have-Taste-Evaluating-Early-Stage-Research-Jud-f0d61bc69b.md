---
title: "rTaste: Do Research Agents Have Taste? Evaluating Early Stage Research Judgment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40488"
tags: ["rTaste", "科研Agent", "实验品味"]
---

# rTaste: Do Research Agents Have Taste? Evaluating Early Stage Research Judgment

构建rTaste评测研究Agent的实验品味，六个前沿模型提出415个最小可行实验，排序能力较随机有优势但未显著优于取首个想法。

[阅读原文](https://arxiv.org/abs/2610.40488)

## 内容

arXiv:2610.40488v1 Announce Type: new
Abstract: Do research agents have taste, the judgment of which experiments are worth running before their outcomes are known? We give six frontier models seven recent NLP papers. Each model, working as a research agent alone or as a team, proposes minimum viable experiments (MVEs), forecasts whether each will pass a threshold it sets and ranks them. A separate executor then attempts every MVE, including those ranked last, and three model auditors judge the results. Of 415 MVEs, 194 are judged sound, valuable and new, but fewer than half of these (73) are also judged beyond the seed paper and non obvious. The agents' first choices match the auditors' most valued experiment more often than a random pick, but are not shown to improve on choosing the experiment written first. Their forecasts beat a base rate but are not measurably more accurate than those of a fresh instance of the same model given only the paper and registrations. Teams cost more without a clear overall improvement in proposal quality. The agents produce many worthwhile experiments, but the evidence that their rankings improve the choice of which to run remains limited. The evaluation harness and a dataset of all 415 MVEs, with their forecasts and audited outcomes, are available at https://github.com/ArtKanke/rTaste.
