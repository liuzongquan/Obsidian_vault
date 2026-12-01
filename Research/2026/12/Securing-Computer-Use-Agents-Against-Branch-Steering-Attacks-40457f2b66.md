---
title: "Securing Computer-Use Agents Against Branch Steering Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.03089"
tags: ["COBRA", "分支引导攻击", "CUA安全"]
---

# Securing Computer-Use Agents Against Branch Steering Attacks

提出分支引导攻击并发布STEER-Bench，指出双LLM模式仍可被利用，COBRA架构将攻击成功率降至0%且保留97%效用。

[阅读原文](https://arxiv.org/abs/2610.03089)

## 内容

arXiv:2610.03089v2 Announce Type: replace-cross
Abstract: Modern Computer Use Agents (CUAs) directly interact with graphical user interfaces and execute third-party web tools, exposing them to indirect prompt injection across every rendered page and tool response. The Dual-LLM pattern uses an isolated Planner LLM (P-LLM) to fix a plan before a Quarantined LLM (Q-LLM) processes untrusted inputs. In graphical environments, committed plans can branch on runtime observations. This exposes agents to branch steering attacks, where an adversary crafts untrusted data to coerce a CUA down a hazardous, pre-approved branch without injecting explicit instructions. We systematically study branch steering attacks and introduce STEER-Bench (101 tasks across 9 domains). On the 74 attack configurations shared by the baselines, attack success is 90.5% against ReAct and 87.8% against CaMeL-NOVA. We then propose COBRA, an architecture that pairs trusted branching plans with ahead-of-time capability constraints, strictly bounding the parameters and destinations each branch may execute. On STEER-Bench, COBRA reduces attack success to 0% while retaining 97% benign utility.
