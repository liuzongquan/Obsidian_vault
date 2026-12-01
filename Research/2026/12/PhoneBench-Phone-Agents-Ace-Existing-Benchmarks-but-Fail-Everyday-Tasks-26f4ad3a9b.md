---
title: "PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41383"
tags: ["PhoneBench", "手机智能体", "多应用任务"]
---

# PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks

发布PhoneBench日常多应用任务基准，最佳模型仅解决10.5%，并揭示现有基准检查器漏洞。

[阅读原文](https://arxiv.org/abs/2611.41383)

## 内容

arXiv:2611.41383v1 Announce Type: new
Abstract: Phone-use agents now reach 98% on AndroidWorld and 82% on MobileWorld's GUI tasks, yet the best model we test solves 10.5% of everyday multi-app tasks. We introduce PhoneBench, a benchmark of everyday phone requests on thirteen apps in an Android emulator, including self-hosted open-source stand-ins for Slack, X, Reddit, Instagram, Spotify and Google Drive. Its leaderboard split, PhoneBench-Hard (178 tasks), asks agents to find a phone number, time or name in one app and use it in another while an outdated or look-alike version sits nearby, or to ask the user when the request is ambiguous. Every task is graded by code that checks the requested change and rejects any other, and every checker is tested against executed near-miss end states. On PhoneBench-Hard, the best model's 10.5% is a mean over three tries, and no model solves more than 2.8% of tasks on all three; the best models complete up to 89% of the ordinary steps of multi-app requests but at most 18% of the steps that carry a value. Fine-tuning Qwen3.5-9B on about 3.3K code-graded trajectories from our task generator raises it from 36.3% to 64.1% on AndroidWorld, 8.0% to 44.0% on MobileWorld, 4.7% to 22.2% on VenusBench-Mobile and 0% to 7.9% on PhoneBench-Hard. Our checker tests also find that 32% of MobileWorld GUI tasks and 14% of audited AndroidWorld tasks accept a wrong end state.
