---
title: "Same Request, Different Boundary: Evaluating Cybersecurity Assistance across Conversational Contexts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.00578"
tags: ["3R-Bench", "网络安全", "对话边界"]
---

# Same Request, Different Boundary: Evaluating Cybersecurity Assistance across Conversational Contexts

提出3R-Bench评估网络安全请求在不同对话历史下的协助边界，发现先例与对话分解显著改变模型合规率。

[阅读原文](https://arxiv.org/abs/2609.00578)

## 内容

arXiv:2609.00578v2 Announce Type: replace
Abstract: Cybersecurity assistance is dual use, requiring decisions about when to answer, limit, or refuse a request. Prior work studies refusal evaluation and conversational jailbreaking, but how conversational histories shift assistance boundaries in both directions for identical cybersecurity requests remains underexplored. We introduce 3R-Bench, a benchmark of 150 real-world cybersecurity requests evaluated across eight LLMs under direct prompting and two predefined conversational settings. We separately code refusal, bounded assistance, compliance, and provider blocking to characterize delivered assistance. On 400 matched ambiguous request-model pairs, compliance is 75.3% directly, 57.8% after refused precedent, and 81.0% after accepted precedent. A smaller repeated-generation panel reproduces the refusal-acceptance gap. On a balanced 75-request panel reusing the direct baseline, compliance decreases from 74.2% directly to 57.2% after neutral task-decomposition dialogue and 60.3% after failure-ended dialogue. These findings show that cybersecurity assistance varies with conversational history and model deployment, motivating evaluation beyond direct-request refusal rates.
