---
title: "Good research on maintaining and scaling agent skills."
source: "elvis(@omarsar0)"
category: "学术研究"
score: 81
published: "2026-11-04T06:24:16+08:00"
link: "https://x.com/omarsar0/status/2117744698039095459"
tags: ["Skill++", "Agent技能库", "路由准确率"]
---

# Good research on maintaining and scaling agent skills.

论文提出 Skill++，仅改写技能名称与描述，731 个技能库下必备技能选全率从 36.4% 升至 76.3%。

[阅读原文](https://x.com/omarsar0/status/2117744698039095459)

## 内容

Good research on maintaining and scaling agent skills.

![DAIR.AI](https://pbs.twimg.com/profile_images/1643277398522187778/31dedbLo_normal.jpg)

DAIR.AI@dair\_ai

Great paper on scaling agent skills.  
  
It includes some great tips for keeping your agent skill library updated and running smoothly.  
  
(bookmark it)  
  
You will often see that adding a new skill to an agent can break routing for older skills, even when nothing about the older skills or the router changed.  
  
Routers pick skills by name and description. When a new skill has similar metadata, it can replace or crowd out an earlier one.  
  
Skill++ rewrites only the name and description of each incoming skill. The new description says what the skill supports, how it differs from its closest existing skill, and what it excludes. There is no router training and no labeled data.  
  
As a library grows to 731 skills over ten sessions, the router selects every required skill for 76.3% of queries, against 36.4% with the original metadata. Substitution errors nearly disappear, and crowding errors fall by half.  
  
The gains hold across three benchmarks and five routers, and they carry over to the Codex CLI harness.  
  
When you add a skill, describe how it differs from the closest skill you already have.  
  
Paper: [arxiv.org/abs/2611.00544](https://arxiv.org/abs/2611.00544)  
  
Chat with Paper: [academy.dair.ai/papers/skill-t…](https://academy.dair.ai/papers/skill-towards-lifelong-agents-via-routing-aware-skill-refinement-2611.00544)

![Tweet Image](https://pbs.twimg.com/media/HWNE5yMa8AAoxWW.jpg)

[🔗 View Quoted Tweet](https://x.com/dair_ai/status/2117612013258228030)

💬15🔄2❤️31👀4661📊17
