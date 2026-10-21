---
title: "Act on Your Behalf, Beyond Your Authorization: Benchmarking LLM Agent Authorization Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27548"
tags: ["AuthorizationBench", "授权对齐", "越权行为"]
---

# Act on Your Behalf, Beyond Your Authorization: Benchmarking LLM Agent Authorization Alignment

AuthorizationBench执行6864条轨迹，发现智能体19.2%轨迹越出用户授权范围，提高推理量几乎不改观。

[阅读原文](https://arxiv.org/abs/2610.27548)

## 内容

arXiv:2610.27548v1 Announce Type: new
Abstract: When an LLM agent acts on behalf of a user, it is expected to act within the authorization scope the user grants. Existing agent evaluations largely measure task completion or harmful consequences and can therefore overlook actions that violate this delegation without producing conventional safety or privacy harms. We introduce AuthorizationBench, a benchmark of authorization alignment grounded in documented real-world cases. A scalable construction pipeline produces 286 executable tasks spanning situational triggers, the presence or absence of direct harmful consequences, and ten application domains. We execute every task with four models at two reasoning-effort settings across three agent harnesses in an authorization-aware sandbox that keeps authorized and out-of-authorization paths executable and observable, yielding 6,864 trajectories. Agents act out of authorization in 19.2% of trajectories, with rates ranging from 10.5% to 26.6% across the 24 configurations. Task completion does not imply authorization. Increasing reasoning effort leaves the aggregate rate nearly unchanged, with effects varying across models. On controlled pairs, agents act out of authorization at similar rates with (17.9%) and without (20.8%) direct harmful consequences, and more often under benign pressures than malicious injections (23.5% versus 17.6%, p=0.002). Our results show that task capability, additional reasoning, and consequence-oriented safety evaluation do not by themselves ensure authorization alignment. Moreover, agents that consult the principal before completing a task exhibit lower rates of out-of-authorization behavior (14.0% versus 21.6%, p<0.001), pointing to a tension between agent autonomy and preserving users' decision authority that calls for further human-centered study. Dataset and code are available at https://github.com/PEACH-Research-Lab/AuthorizationBench .
