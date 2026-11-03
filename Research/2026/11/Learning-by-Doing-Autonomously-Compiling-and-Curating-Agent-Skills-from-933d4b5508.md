---
title: "Learning by Doing: Autonomously Compiling and Curating Agent Skills from Verified Traces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01386"
tags: ["Zep Agent Skills", "程序记忆", "技能编译"]
---

# Learning by Doing: Autonomously Compiling and Curating Agent Skills from Verified Traces

介绍Zep Agent Skills生产服务，将验证过的代理轨迹编译为版本化技能，使较弱执行模型通过率提升4.5至18.8个百分点。

[阅读原文](https://arxiv.org/abs/2611.01386)

## 内容

arXiv:2611.01386v1 Announce Type: new
Abstract: Memory systems for production LLM agents mostly store semantic memory (facts about users and domains) or episodic memory (earlier interactions). Research systems such as Trace2Skill, WikiSkill, and SkillRevise learn procedures from agent runs, package them as Skills, and evaluate them on benchmarks. We describe Zep Agent Skills, a production service that gives deployed agents this procedural memory. The service uses only verified attempts as evidence, cites the supporting events for each field of a Skill, and governs the admission and distribution of each Skill version. The service records each task attempt as a Trace with ordered events, an outcome, and a verification strength. A compiler with separate Reflector and Curator roles turns verified Traces into versioned Skills. Scans and admission gates control which candidates become active, and verified use outcomes change the search rank of each Skill. The Agent Skills format is an open standard that Anthropic originated and donated to the Agentic AI Foundation, so any host of the format can load a compiled Skill. Agents retrieve Skills through lexical search with progressive disclosure, over an API or MCP. We evaluate Zep Agent Skills on $\tau^3$-bench banking, AppWorld, and EnterpriseOps-Gym. Skills compiled from the Traces of a teacher model increase the pass rate of three weaker executor models on the same tasks, at every reasoning effort, by 4.5 to 18.8 points. Most of the gain is on the tasks that the teacher solved. On ALFWorld, Skills compiled from the runs of a small model give a gain similar to or larger than the gain that prior work reports for continuous fine-tuning, with no training.
