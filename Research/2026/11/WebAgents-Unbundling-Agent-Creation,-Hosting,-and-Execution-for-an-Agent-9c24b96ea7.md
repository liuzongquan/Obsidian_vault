---
title: "WebAgents: Unbundling Agent Creation, Hosting, and Execution for an Agent-Native Web"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21978"
tags: ["WebAgents", "agent.pkg", "Agentic Web"]
---

# WebAgents: Unbundling Agent Creation, Hosting, and Execution for an Agent-Native Web

论文提出WebAgents解耦Agent创建、托管与执行，在受控测试中阻断全部716例注入违规。

[阅读原文](https://arxiv.org/abs/2611.21978)

## 内容

arXiv:2611.21978v1 Announce Type: new
Abstract: Large language models are moving from isolated assistants toward autonomous agents that can plan, use tools, and coordinate with others, motivating an emerging Agentic Web of independently developed agents and services. Realizing this vision requires agent behavior to move across creators, hosts, and runtimes without coupling publication to a particular execution environment or transferring authority over user resources. We introduce WebAgents, which unbundles these roles through a signed agent.pkg that carries portable workflows, skills, schemas, and resource requirements. An OpenClaw-based agent-native browser/runtime verifies the package, obtains authorization, and binds it at run time to user-controlled models, tools, permissions, and budgets, while hosts distribute the public program and may retain private services server-side. We demonstrate this contract with three unrelated workflows executed unchanged under local and API-backed models, including literature review with live services and a website-published travel agent using semantic tools and user-selected personal resources. In a controlled suite, WebAgents explicitly blocks all 716 injected contract violations while accepting all 295 matched benign controls, with median automated pre-execution processing below 0.5 s for all three packages. We conclude by outlining a path toward NANDA-based discovery and interoperable package ecosystems while retaining execution authority in the user's runtime.
