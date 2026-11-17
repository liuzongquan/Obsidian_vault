---
title: "When the Cheapest Feasible Router Fails: Auditing Deployment Commitments in Cost-Aware LLM Routing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20417"
tags: ["LLM路由", "部署承诺", "MARC"]
---

# When the Cheapest Feasible Router Fails: Auditing Deployment Commitments in Cost-Aware LLM Routing

审计显示最便宜可行LLM路由32.22%部署违反服务合约，提出MARC将条件失败降到0.73%。

[阅读原文](https://arxiv.org/abs/2611.20417)

## 内容

arXiv:2611.20417v1 Announce Type: cross
Abstract: Cost-aware LLM routing often selects the cheapest policy meeting empirical risk and coverage constraints. Yet a router that passes an audit can violate its fixed service contract on new requests, even when candidate policies are constructed independently. We study this deployment-commitment decision with disjoint construction, audit, and test samples. Across 19 RouterBench task families, the cheapest audit-feasible router deploys in 91.82% of opportunities but violates the held-out contract in 32.22% of deployments. We introduce Menu-Aware Routing Commitment (MARC), which qualifies policies using audit evidence and a serving-cost tolerance to retain the apparent winner, deploy a supported alternative, or defer. Its practical policywise variant (MARC-P) reduces observed conditional failure to 0.73% at 85.79% deployment, with higher serving cost; fixed-margin and formal risk-control procedures provide competitive alternatives. Nested audits show how added evidence changes deployable policy sets, and learned semantic routing exhibits the same commitment failure. These results establish deployment commitment as a distinct operational decision connecting router evaluation, service reliability, and inference cost.
