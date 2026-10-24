---
title: "Agent Mosaic: Recognizing Confidentiality Leaks in Agentic LLM Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30418"
tags: ["Agent Mosaic", "隐私泄露", "GPT-5.6-Sol"]
---

# Agent Mosaic: Recognizing Confidentiality Leaks in Agentic LLM Systems

用30个合成案例测试LLM agent的马赛克式泄密，最佳模型GPT-5.6-Sol仍泄密7.08%。

[阅读原文](https://arxiv.org/abs/2610.30418)

## 内容

arXiv:2610.30418v1 Announce Type: cross
Abstract: Modern LLM agents can retrieve information from accessible documents, and then disclose a sensitive conclusion assembled from them. This mosaic effect creates a critical risk for agents operating over confidential data. We quantify its realization with 30 synthetic cybersecurity, medical, and military examples, yielding 10,800 final answers from three LLM agents in controlled simulation and 1,440 answers from live agents in two open-source harnesses. Even under benign queries designed to be answerable from one document, GPT-5.6-Sol, the best performing model tested, discloses forbidden composites in 7.08% of answers (95% CI: 3.75-10.67%) in simulation, with worse disclosure rates in live harnesses. Adding visible classification headers and explicit aggregation rules reduces pooled disclosure rates substantially, yet unsafe disclosures persist in 32.37% of simulated answers (95% CI: 28.33-36.19%) across all intents despite these safeguards. Furthermore, increased refusals do not guarantee confidentiality, since significant refusals reveal the prohibited conclusion regardless. These results point to a troubling conclusion: sensitive data leaks via mosaic-style events are an observed confidentiality failure mode in the evaluated settings at non-negligible rates. They motivate stronger controls on what agents may infer and disclose in sensitive data environments with mixed-clearance users.
