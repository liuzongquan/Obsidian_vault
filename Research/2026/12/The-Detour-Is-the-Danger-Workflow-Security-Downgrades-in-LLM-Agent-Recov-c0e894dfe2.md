---
title: "The Detour Is the Danger: Workflow Security Downgrades in LLM Agent Recovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33605"
tags: ["智能体恢复", "安全降级", "ARGUS"]
---

# The Detour Is the Danger: Workflow Security Downgrades in LLM Agent Recovery

揭示智能体故障恢复会丢弃原工作流安全约束，ARGUS义务保持框架阻断全部保护丢失。

[阅读原文](https://arxiv.org/abs/2611.33605)

## 内容

arXiv:2611.33605v2 Announce Type: replace-cross
Abstract: LLM agents increasingly rely on external tools and reusable Skills to execute complex workflows, autonomously replanning when operations fail. However, such recovery may preserve task functionality while silently discarding the security protections required by the original workflow. In this paper, we investigate workflow security downgrade, a failure-induced security threat in which agents execute sensitive operations without satisfying their original protection requirements. Unlike prompt injection, this threat exploits autonomous recovery decisions triggered by execution failures, without modifying instructions or tool definitions. We systematically evaluate this behavior through fault injection in an executable MCP/Skill environment spanning seven LLMs, twelve task templates, and three security-sensitive domains. To address this threat, we propose ARGUS, an obligation-preserving recovery framework that combines resource-bound security evidence, isolated recovery-plan validation, and execution-time enforcement. In a separate 864-run evaluation, ARGUS prevents all observed protection-loss events under enforcement, while recovery assistance yields model-dependent improvements in protected task completion over blocking alone. Our findings demonstrate that secure agent recovery requires preserving security obligations across workflow changes, rather than merely restoring task functionality.
