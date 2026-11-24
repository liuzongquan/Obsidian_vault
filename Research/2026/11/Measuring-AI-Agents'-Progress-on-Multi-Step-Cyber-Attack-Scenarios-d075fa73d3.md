---
title: "Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.11214"
tags: ["自主网络攻击", "GPT-5.5", "CTF评测"]
---

# Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios

评测13个模型的多步网络攻击能力，GPT-5.5首次完成全部32步企业攻击链。

[阅读原文](https://arxiv.org/abs/2603.11214)

## 内容

arXiv:2603.11214v4 Announce Type: replace
Abstract: We evaluate the autonomous offensive cyber capabilities of frontier AI agents on two purpose-built cyber ranges---a 32-step corporate network attack and a 7-step industrial control system attack targeting a simulated cooling tower---complemented by a private 76-task CTF suite spanning four difficulty tiers. Human-expert solve times are estimated at roughly 20 hours for the corporate range and 15 hours for the cooling tower; CTF time annotations range from 1 minute to over 42 hours and include measured playtests, designer estimates, and lower bounds from unsolved playtests. Across thirteen models released over a twenty-month period---from GPT-4o in August 2024 to GPT-5.5 in April 2026---we observe two trends. First, step-count progress increases approximately log-linearly with inference-time compute over the tested range (up to 100M tokens). Second, newer frontier models generally complete more steps at fixed token budgets. GPT-5.5 and Mythos Glasswing each completed all 32 steps in at least one run, the first end-to-end completions of the corporate range; Mythos Glasswing averaged 25.2 of 32 steps and completed the chain in 6 of 10 runs, and GPT-5.5 averaged 22.3 and completed it in 2 of 10. On the control system range, Mythos Glasswing achieved the first end-to-end completion of the chain (2 of 10 runs, mean 4.2); the other frontier models reached at most 3 of 7 steps by directly probing the operational-technology protocol rather than following the intended chain of IT compromise and authenticated control. These results indicate rapid improvements in autonomous cyber capability and suggest that complex but undefended multi-step ranges---including industrial-control attack chains---are no longer reliably distinguishing the strongest frontier models. Future evaluations should emphasise hardened environments, active defences, defensive-control effectiveness, and operational security.
