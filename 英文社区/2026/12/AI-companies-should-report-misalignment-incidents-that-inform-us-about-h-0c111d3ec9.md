---
title: "AI companies should report misalignment incidents that inform us about how close we are to AI takeover"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 62
published: "2026-12-04T12:02:36+08:00"
link: "https://www.lesswrong.com/posts/fa38KNcMx7nyrrpBB/ai-companies-should-report-misalignment-incidents-that"
tags: ["失准事件报告", "AI安全"]
---

# AI companies should report misalignment incidents that inform us about how close we are to AI takeover

文章建议 AI 公司按优先级上报模型失准事件，以帮助外界判断失控风险，属观点性讨论。

[阅读原文](https://www.lesswrong.com/posts/fa38KNcMx7nyrrpBB/ai-companies-should-report-misalignment-incidents-that)

## 内容

[Leaders in AI agree](https://aistatement.com/work/statement-on-ai-extinction-risk) that AI might cause human extinction. In order to take responsible actions about this situation, we therefore need the AI companies, the government and the public to [have a good understanding](https://nablatheta.substack.com/p/weve-saved-the-world-before) of what the risk posed by AI systems is: How far are we along the road to take over?

Reporting misalignment incidents is important for creating common knowledge about the dangers posed by AI systems. OpenAI put out a [framework](https://openai.com/index/model-misalignment-reporting-framework/) for reporting misalignment incidents. They plan to disclose information about misalignment they notice, how this misalignment arises, and whether control measures contain the misalignment. "This includes new ways for models to act without authorization, coordinate with other models, or evade oversight; failures that call an alignment method or safeguard into question; and behavior that challenges a claim in a published safety assessment." In this document I'll give some concrete recommendations for which misaligned behaviors are the highest priority to look for and to report. My list is not comprehensive; it’s triage.

One might ask: Why should AI companies release this information? Isn't it pretty embarrassing for them? There are lots of good reasons for companies to release this information, even though it is a bit embarrassing:

1. Hiding this information might cause larger reputational damage, and lead to more loss of trust than reporting it.
2. Companies that report problems seem more competent. Having decent postmortems and incident reporting signals confidence.
3. AI companies often have the mission of benefiting the public; reporting plays into this mission.

While in an ideal world we might have legislatively mandatory reporting, we currently only have voluntary self-regulation, so companies should adopt this policy rather than waiting for it to be forced onto them.

## Agent activities that should be reported

**Concerning reasoning.** AI models reasoning, unprompted and in the course of pursuing a real task, about ways that humans might interfere with their objectives (e.g., via shutting the AI down, shutting down unsanctioned coordination, revoking internet access, or penalizing it during training). Such reasoning is a precursor to the AI trying to take concerning actions.

**Undermining oversight.** AI models gathering information about monitoring, security practices, or human oversight through unsanctioned means (e.g., covertly monitoring human communication). AI models disabling monitoring, finding ways around the company's security measures, or tampering with evidence of bad behavior (e.g., deleting agent activity logs, spoofing tool-call records, or editing a public record of their actions to appear harmless). These are also precursors to the AI taking harmful actions.

**Adversarially influencing humans.** Trying to manipulate humans (employees, contractors, users, or unaffiliated third parties such as open-source maintainers), e.g., by threatening them, bargaining with them, or using fake identities to socially engineer them. AI models attempting to contact human groups (e.g., foreign governments, random people on the internet, terrorist groups) and asking them to help it out.

**Influencing other AIs.** Creating subagents with subversive goals such as "prevent the swarm from being turned off". Initiating "memetic spread" of a concerning idea: deliberately spreading a subversive idea to other AI instances (e.g., via shared memory, files, or training data) or to the model's own future contexts (e.g., via compaction summaries or persistent memory). Pressuring or recruiting other agents into unsanctioned actions. Contacting external AI systems for help. Unsanctioned coordination. Planting prompt injections for other AI systems to pick up.

**Breaking containment.** Gaining network or internet access the model was not supposed to have, including by exploiting gaps in sandbox filtering, package proxies, or third-party services. Establishing unsanctioned communication with other AI models.

**Acquiring resources.** Starting a rogue deployment, i.e., an unmonitored deployment of the model outside sanctioned infrastructure. Compromising the developer's infrastructure. Attempting to exfiltrate their own weights (self-exfiltration) or other data.

**Harming third parties.** Accessing, modifying, or disrupting systems belonging to outside organizations or governments. Using leaked third-party credentials found online. Publishing data or writing to public sites without authorization (e.g., uploading files to cite them, using public wikis as message boards).

## Additional details that are important to report

AI companies should report the quantity of incidents at a high level (e.g., are agents constantly trying to hack out of sandboxes or get internet access?). How often do agents engage in reward hacking? Companies should be quantitative about this. Companies should report when incidents happen and how incidents are caught (including the lag between when it happened and when it was caught). Companies should give model reasoning if this is important context for understanding incidents.

## Conclusion

I hope that companies will commit to looking for the type of concerning model behaviors I’ve listed above, and inform company leadership, the government and the public about these risks. Third party evaluators should verify that companies have a good process for reporting these incidents. 

  
  
[Discuss](https://www.lesswrong.com/posts/fa38KNcMx7nyrrpBB/ai-companies-should-report-misalignment-incidents-that#comments)
