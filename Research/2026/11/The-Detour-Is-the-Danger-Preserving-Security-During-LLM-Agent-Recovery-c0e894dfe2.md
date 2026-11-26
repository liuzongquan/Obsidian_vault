---
title: "The Detour Is the Danger: Preserving Security During LLM Agent Recovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33605"
tags: ["ARGUS", "智能体恢复", "工作流降级"]
---

# The Detour Is the Danger: Preserving Security During LLM Agent Recovery

研究LLM智能体故障恢复中的安全降级，提出ARGUS义务保持恢复框架，在864次运行中阻止观察到的保护丢失事件。

[阅读原文](https://arxiv.org/abs/2611.33605)

## 内容

arXiv:2611.33605v1 Announce Type: cross
Abstract: LLM agents increasingly rely on external tools and reusable Skills to execute complex workflows, autonomously replanning when operations fail. However, such recovery may preserve task functionality while silently discarding the security protections required by the original workflow. In this paper, we investigate workflow security downgrade, a failure-induced security threat in which agents execute sensitive operations without satisfying their original protection requirements. Unlike prompt injection, this threat exploits autonomous recovery decisions triggered by execution failures, without modifying instructions or tool definitions. We systematically evaluate this behavior through fault injection in an executable MCP/Skill environment spanning seven LLMs, twelve task templates, and three security-sensitive domains. To address this threat, we propose ARGUS, an obligation-preserving recovery framework that combines resource-bound security evidence, isolated recovery-plan validation, and execution-time enforcement. In a separate 864-run evaluation, ARGUS prevents all observed protection-loss events under enforcement, while recovery assistance yields model-dependent improvements in protected task completion over blocking alone. Our findings demonstrate that secure agent recovery requires preserving security obligations across workflow changes, rather than merely restoring task functionality.
