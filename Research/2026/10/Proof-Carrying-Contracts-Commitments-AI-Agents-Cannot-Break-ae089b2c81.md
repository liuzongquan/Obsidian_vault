---
title: "Proof-Carrying Contracts: Commitments AI Agents Cannot Break"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28484"
tags: ["PC2", "可验证合约", "Agent安全"]
---

# Proof-Carrying Contracts: Commitments AI Agents Cannot Break

提出携带证明的合约PC2，Agent执行前须提交约束保持的可机器校验证明，由Airlock验证放行。

[阅读原文](https://arxiv.org/abs/2610.28484)

## 内容

arXiv:2610.28484v1 Announce Type: new
Abstract: AI agents increasingly act on behalf of people or other agents, purchasing services, exchanging information and delegating work. What an agent must respect is written in instructions, policies or agreements, but text alone cannot make it comply. It may make mistakes, be redirected by what it reads, or pursue different interests. For an economy of such agents to function, parties need agreements they can rely on without inspecting or trusting one another's agents. We introduce Proof-Carrying Contracts (PC2), a framework for making agreed constraints enforceable throughout an agent's interactions with a system. Before a requested operation can run, the agent must supply a machine-checkable proof that it preserves the agreed constraints in every case allowed by its model. An execution system called the Airlock checks the proof and controls access to the operation. The parties specify the conditions to preserve, while the agent supplies the reasoning needed to justify its decisions and remains free to adapt its strategy. This avoids having to design a separate permission policy and prove that every decision it permits is safe. We prove that the constraints hold at every instant during execution, even for an adversarial agent, and identify when this implies safety in the world. Reusable capability modules provide tools and guarantees from which contracts can be constructed. PC2 provides a foundation for an agent economy whose agreements protect both those delegating work and those carrying it out.
