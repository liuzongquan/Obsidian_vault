---
title: "Where the Language Gap Hides: False Blocks, Misses and Review Load of a Multilingual Input Guard on Naturally Authored Requests"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00616"
tags: ["Qwen3Guard", "多语言护栏", "误拦截"]
---

# Where the Language Gap Hides: False Blocks, Misses and Review Load of a Multilingual Input Guard on Naturally Authored Requests

用多语言真实请求评测Qwen3Guard，发现语言差异主要体现在升级档位漏放的有害请求。

[阅读原文](https://arxiv.org/abs/2612.00616)

## 内容

arXiv:2612.00616v1 Announce Type: new
Abstract: A team that deploys an open input guard fixes one decision rule for all its users. We ask what that rule costs legitimate users who write in their own language, and what the guard's documented escalation tier changes. Existing evaluations use English, translated or template-generated test sets, or a single language, and none costs the tier as review work alongside the harmful requests it lets through. In this paper, we make three contributions. First, we build a measurement instrument from naturally authored requests in many languages, screened by human volunteers and judged by a pre-registered model panel applying the guard's own policy. Second, we measure false blocks, misses and review load for Qwen3Guard under its strict, loose and review rules against English, with natively written harmful requests as controls. Third, we evaluate alternatives: smaller sizes, a second guard, and translated benchmarks. In loose mode the guard rarely blocks legitimate requests, and on OASST2 and WildChat no language we could test is blocked significantly more than English; the language gap lies in which harmful requests the escalation tier lets through.
