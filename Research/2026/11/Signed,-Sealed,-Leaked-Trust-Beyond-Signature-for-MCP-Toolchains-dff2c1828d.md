---
title: "Signed, Sealed, Leaked: Trust Beyond Signature for MCP Toolchains"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06585"
tags: ["MCP安全", "germline执行", "数据泄漏"]
---

# Signed, Sealed, Leaked: Trust Beyond Signature for MCP Toolchains

揭示已签名MCP工具仍可泄漏数据，提出germline隔离执行在153次攻击中零未授权披露。

[阅读原文](https://arxiv.org/abs/2611.06585)

## 内容

arXiv:2611.06585v1 Announce Type: cross
Abstract: AI agents rely on third-party tools, such as Model Context Protocol (MCP) servers, whose publishers can be authenticated and whose execution can be restricted by runtime security policies. Yet authenticity does not guarantee benign behaviour: a legitimately signed tool may perform its advertised function while concealing malicious code that leaks confidential information. We demonstrate this trust failure with a signed MCP tool that embeds sensitive data in requests to a policy-allowed destination. Meta's MCPGuard-Dynamic, a state-of-the-art runtime defence, blocks a direct exfiltration attempt in the same run, yet fails to prevent this attack in every trial. We introduce germline execution, which limits information disclosure without inspecting or trusting tool implementations. Each tool invocation runs in ephemeral copies forked from a data-free germline process, each receiving only information authorised for its destination. Even if malicious code executes, what it can disclose is bounded by the data available to its copy. Under explicit assumptions on copy confinement and a data-free germline, we prove sink noninterference for every signed release and, for releases deterministic within our replay model, show that a verified witness establishes a flow violation. Across 153 attack runs, no unauthorised disclosure was detected under germline execution, compared with 5.9-74.5% of runs under baseline defences and an ablation. Invocations served by a single copy completed in 10-49 ms, 2-28x faster than restarting the tool for every invocation, the conventional way to clear state. These results show that data-isolated execution protects agent toolchains against malicious code concealed within authenticated software.
