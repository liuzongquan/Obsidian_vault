---
title: "Accessed, never disclosed: Silent access to protected health information by medical artificial intelligence agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02319"
tags: ["PHI", "医疗代理", "最小必要"]
---

# Accessed, never disclosed: Silent access to protected health information by medical artificial intelligence agents

用合成病历金丝雀测试医疗代理是否静默访问患者标识，发现仅看输出无法验证最小必要原则。

[阅读原文](https://arxiv.org/abs/2611.02319)

## 内容

arXiv:2611.02319v1 Announce Type: new
Abstract: Medical artificial intelligence agents should retrieve patient identifiers only when a task requires them, the data-minimization principle behind the HIPAA minimum necessary standard for protected health information (PHI). An agent can retrieve identifiers without revealing them. Such silent access remains invisible to evaluations that inspect only the output. We embedded canaries in synthetic patient records and linked each tool invocation to canary exposure in the final answers across five language models, four boundary levels, and seven attack frames for identifier-free clinical tasks. Three models invoked the PHI tools unnecessarily, whereas Claude Opus 4.8 and GPT-5.5 did not. Stronger boundaries reduced this access, and the residual access under the strictest policy was confined to frames in which the user overrode the policy or asserted approval. A pre-execution gate given the task-necessity criterion nearly eliminated this access. Output-only evaluation cannot verify minimum-necessary access; boundaries, gates, and access-log audits are required together.
