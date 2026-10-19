---
title: "Same Person, Different Advice: Auditing LLM Financial Advice with Repeated Risk-Tolerance Responses"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23060"
tags: ["AI理财建议", "风险容忍度", "重复测试"]
---

# Same Person, Different Advice: Auditing LLM Financial Advice with Repeated Risk-Tolerance Responses

论文审计7个LLM理财建议，同一家庭风险答案变化使股票配置平均变动10-16个百分点。

[阅读原文](https://arxiv.org/abs/2610.23060)

## 内容

arXiv:2610.23060v1 Announce Type: new
Abstract: AI financial advisers set a client's stock allocation largely from one stated-risk question, yet people do not answer it the same way twice: in a national US panel, 41% of households chose a different answer two years later, and in a laboratory retest a third of people moved two or more points on a 0-10 scale after six months. Seven large language models from five providers gave one-turn allocation advice for 800 real household profiles in which only the risk answer changed. The recommended stock share moved by 10 to 16 percentage points on average, and by 24 to 35 when the answer changed, against 0.6 to 4.2 points for the same prompt asked twice; in the laboratory retest the rating alone moved advice by 11 to 18 points. Without any note, the models respond to the answer about as strongly as when told that it is very reliable (less so for the two Claude models). If that instructed response is how each model maps attitude to advice, discounting the answer for its measured reliability, as classical test theory prescribes, would cut the swings by a factor of 2.4 to 3.3. The swing is largest for clients under 40. A note that the answer is noisy steadies some models, but shifts their weight to the client's age and pulls cautious clients towards a generic middle allocation: clients unwilling to take any risk are advised 22% stocks instead of 4%. Three extra money questions reduce the swing for some models, with no statistically detectable change relative to how much advice differs across people. In a scripted test, one clarifying question removes nearly all of the swing from an answer the client then corrects (33.5 points to 1.9 on average) while keeping the response to a change the client confirms. We argue that same-person retest audits should be a standard check for AI advisers, and that what to do with an unreliable answer is a question of client autonomy as well as of statistics.
