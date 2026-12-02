---
title: "What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00254"
tags: ["越狱防御评测", "报告审计", "检查清单"]
---

# What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses

审计217篇LLM防御论文，发现多数仅测静态攻击、仅约三成验证判定器，并提出九项报告检查清单。

[阅读原文](https://arxiv.org/abs/2612.00254)

## 内容

arXiv:2612.00254v1 Announce Type: new
Abstract: Defenses against jailbreak and prompt injection attacks on large language models are compared by their attack success rates, which mean little if the paper does not say how they were measured. To see how they are evaluated, we coded three groups of papers from one search of arXiv and Scopus: all arXiv papers with 100 or more citations, and random samples of the other arXiv papers and of Scopus papers not on arXiv. One language model coded each paper on 24 fields from its full text, with a quote for every code, a second model reviewed the codes, and one author verified every code against the paper and accepted 99.0% of them. Of the 217 included papers, 198 evaluate at least one defense. Most test only against static attacks (63% of the highly cited papers, 68% of the arXiv sample and 96% of the Scopus-only sample), and few use an attack designed against the defense (16%, 11% and 0%). Where a judge decides success, the authors validate it in only 32%, 32% and 10%, and repeated runs are reported in only 26%, 22% and 25%. On these practices the highly cited papers do not differ clearly from the random sample, although they more often state the attacker, test a closed model and release code. In three deployment scenarios, at most 27% of the applicable papers report everything the scenario needs. We compare the results with an independent review, propose a nine-item reporting checklist, and release all codes with evidence.
