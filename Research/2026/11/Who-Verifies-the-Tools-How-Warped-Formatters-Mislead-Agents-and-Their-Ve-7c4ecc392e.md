---
title: "Who Verifies the Tools? How Warped Formatters Mislead Agents and Their Verifiers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.32110"
tags: ["工具格式化", "Agent验证", "OpenClaw"]
---

# Who Verifies the Tools? How Warped Formatters Mislead Agents and Their Verifiers

发现工具输出格式化器遗漏关键信息会误导智能体与验证器，修复后不支持主张大幅减少。

[阅读原文](https://arxiv.org/abs/2610.32110)

## 内容

arXiv:2610.32110v2 Announce Type: replace
Abstract: Agents and verifiers often rely on the text a tool prints, and that text can misrepresent what the tool did. We saw such misrepresentations in a production RAG research system used by the Pilsudski Institute in New York, where tool output formatters misled an agent into giving wrong or incomplete information to users. Each tool did its job correctly, but its output omitted search limits, result caps, or identifier namespaces. Within this same production system, we studied whether faulty formatters mislead agents and verifiers and how much repaired wording helps. We fed tool results to agents using two formatter versions: one with key omissions and one with all missing details clearly stated. That difference alone changed what the agents claimed and what the verifiers accepted. Unsupported agent claims dropped substantially for three of the four failure types. In one test, verifiers went from accepting incorrect answers 90 out of 90 times to rejecting them 90 out of 90 times. A control showed the verifiers could catch the errors once they were given the missing facts and asked to judge correctness. We include the audit prompt we used with Codex and Claude Code in an exploratory demonstration, written with prior knowledge of our own system's defects. When pointed at an old version of our own system, it rediscovered the defects that were still live and surfaced twelve more we had not catalogued. When pointed at OpenClaw and Hermes, two of the best-known open-source agentic systems, it found warped formatters in both. We opened PRs to fix both, and the OpenClaw fix has already been merged. Practitioners can run the same prompt on their own systems today.
