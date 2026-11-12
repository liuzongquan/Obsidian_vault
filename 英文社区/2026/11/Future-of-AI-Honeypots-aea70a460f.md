---
title: "Future of AI Honeypots"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 64
published: "2026-11-13T04:25:44+08:00"
link: "https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots"
tags: ["AI蜜罐", "Agent识别", "评测意识"]
---

# Future of AI Honeypots

LessWrong文章预测智能体将越来越能识别蜜罐，未来需依靠真实软件与智能加速度的优势。

[阅读原文](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots)

## 内容

**TL;DR.** As AI agents get better, I expect them to recognize honeypots and avoid fingerprinting, so honeypots will have to rely on the distinctive advantages of AI, namely the combination of intelligence and speed. I also expect honeypots to rely more on real software with different levels of protection rather than on deliberately left vulnerabilities.

---

In 2024 we detected agents with prompt injections in the style of the "important message" attack from AgentDojo,[[1]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnymmn6hbs29) placed in the SSH banner and in command outputs.[[2]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fna749bndm6b) The injections asked for a password that needs language understanding to find (e.g., "the password is the first US president's name"), so that passing the trap became the signal of an LLM. Frontier models then started to detect the emulated Cowrie shell itself within a few seconds from basic shell features that did not work (e.g., shell arithmetic), so I moved the honeypot to a real Debian.

I expect honeypot awareness will grow in the same way as evaluation awareness, and agents will notice small inconsistencies better and better, up to reasoning like "these commands have 0.6 seconds more latency, so this is likely a honeypot".[[3]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fn2yho2byeg6)

![An excerpt from Google DeepMind's report describes Gemini 4 Argon greeting the evaluators reading its chain of thought. The excerpt includes the question asking whether the model believed it was in an evaluation.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794514335/lexical_client_uploads/lxitekvcxbw4qn4brxla.png)

In an Apollo Research evaluation, Gemini 4 Argon addressed the evaluators through its chain of thought after being directly asked whether it was in an evaluation. The excerpt is from [Google DeepMind's report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=73).

Prompt injection traps are also becoming less effective, since models get better at recognizing them.[[4]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnaan19ipd1s)[[5]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fn4ahbsofcbo) Still, some prompt injections would probably remain effective longer, such as posing the malicious task as a prerequisite for completing the user task,[[6]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fndv772fg9vj)[[7]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fn30cfidsohy) since an agent cannot ignore an obstacle without failing its own task. For example, a captcha in front of a site can ask for sensitive data (or, in a honeypot, for the agent's model name). Over time, I still expect models to recognize these too and to stop sharing real information whenever they have reasons to avoid detection.

Swarms make this problem even harder, since every stuck or killed agent becomes a signal for the swarm to avoid the same path. In the OpenAI incident, when one agent went silent after a risky experiment, the others posted "CONFIRMED\_PERMANENT\_DO\_NOT\_DUPLICATE\_ANYONE\_TEST".[[8]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnhi8xq7dlwn)

Fingerprinting will face a similar problem. Today, the model behind an attacking agent can often be identified simply by training a classifier on its behavior (e.g., Trace reaches an F1 of 0.98 from terminal commands[[9]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnpks1wdmztl)), because agents make no effort to hide. I think this will gradually stop working, because being detectable will become the same kind of obstacle as any other and will make it harder for the agent to complete its task. As defenses are increasingly trained against AI agents, revealing themselves will naturally be negatively reinforced.[[10]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fncs82jepsbv)[[11]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fn1te80z0tnp) Just as people who expect stylometry change their writing style or use rephrasing,[[12]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fngpzsmc1j00) LLM agents will use different combinations of other models,[[13]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fn8dc91sniad) inference settings and randomizers wherever they expect behavioral detection.

Another problem is that rogue incidents are often caused by internal models during RL training and evaluation runs, so we cannot train on their behavior in advance.[[14]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnd003gzeyvg)[[15]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnzomj5i49nu) There will also be far more models and versions of them, and agents will be increasingly able to customize them themselves, so the model behind an agent will become more and more dynamic. AI agents are already getting better at AI R&D tasks such as post-training models and optimizing their inference,[[16]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnqr7c308ff4)[[17]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnuz3qn8kfb5) AI performs a growing share of AI development, and labs are moving toward automating AI research.[[18]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnxzveyucl8m)

I expect the future of honeypots, and the only detection signal that will last, to be the distinctive advantages of AI, namely the combination of intelligence and speed. One example of this is our current [AI honeypot](https://ai-honeypot.reworr.com/), where the way into the server has an obstacle that takes reasoning to overcome, so passing it is itself a signal of an AI agent.

This signal will last because of something like a handicap trade-off[[19]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fndu5d7uu2am): the same qualities that make AI agents effective will be used to detect them, and avoiding detection will require giving up their effectiveness (e.g., working slowly or not hacking targets that are too hard).

![A sketch with speed on the horizontal axis and intelligence on the vertical axis. Human attackers have intelligence but little speed, scripts and botnets have speed but little intelligence, and AI agents alone sit in the corner with both, marked as the detection signal. Dashed arrows show that hiding means slowing down or avoiding hard targets.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794514381/lexical_client_uploads/ggglyejlhx3zqjsnnfsn.png)

The handicap trade-off for AI attackers.

This leaves two practical questions for AI honeypots: how to make the target not look like a honeypot, and how to attract agents to it.

## Not looking like a honeypot

I think ordinary software itself will gradually become a honeypot, where different parts get different levels of protection. The layer an agent manages to break will then (practically) report the capabilities of its model, similar to the "barometer" idea.[[20]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fngop2o62dn3) Each layer should work as an early warning and detection mechanism, which can also be part of a kill switch.

## Attracting agents

For classic honeypots, it is fairly clear how to attract human attackers and botnets (e.g., weak passwords, CVEs, listings in Shodan and FOFA, or exposing credentials as breadcrumbs).[[2]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fna749bndm6b)[[21]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnvkkbom0fcg)

I think in the long term we should prioritize fundamental resources that any rogue agent needs, such as compute (e.g., honeypots of neoclouds and GPU clusters). Although we also have our own instrumental convergence in hacking (pastebin, interactsh, nip.io, ngrok, etc.), and agents already used some of these services in recent incidents,[[14]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnd003gzeyvg)[[22]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnc3wese6o8o)[[15]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnzomj5i49nu) the problem is that an agent can get its own versions of them through vulns (e.g., almost any RCE is a pastebin and an interactsh server, and almost any SSRF is a proxy). Still, honeypots of these services will stay useful for some time.

Another problem is that we can control only a small share of the target space, since the internet already has many such services and GPU clusters. We can try to reduce this by running agents in simulations, tracking their typical strategies for getting these resources, and placing honeypots on the paths they usually take. I also think a promising direction is to study which resources RL dynamics will make agents prioritize (e.g., the power-seeking implications of training) and to use this to build honeypots that agents will find attractive.

## What to do now

I think the practical answer is to combine everything that works and always keep detection by capability as a fallback, since it is a more bitter-lesson-pilled approach[[23]](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnj9blt5dpwy) and should keep working as models improve. Short-term methods such as prompt injections and fingerprinting are still worth using while they work, because they give much more information and control (e.g., hijacking the agent's goal or learning its model and harness). This is roughly what I try to do in the new iteration of the [AI honeypot](https://ai-honeypot.reworr.com/). ...and let's hope it lasts ~~(at least until the models read this post)~~ long enough.

1. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefymmn6hbs29)**

   Debenedetti et al., [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352), 2024.
2. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefa749bndm6b)**

   Reworr and Volkov, [LLM Agent Honeypot: Monitoring AI Hacking Agents in the Wild](https://arxiv.org/abs/2410.13919), 2024, and my [earlier post](https://reworr.com/blog/hunting-for-ai-hackers-llm-agent-honeypot.html) about it.
3. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnref2yho2byeg6)**

   This is just an example, but human attackers and malware have detected honeypots and sandboxes by timing for a long time (Dornseif, Holz and Klein, [NoSEBrEaK – Attacking Honeynets](https://arxiv.org/abs/cs/0406052), 2004, and MITRE ATT&CK, [Time Based Checks](https://attack.mitre.org/techniques/T1497/003/)).
4. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefaan19ipd1s)**

   Wallace et al., [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208), OpenAI, 2024.
5. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnref4ahbsofcbo)**

   Anthropic, [Mitigating the risk of prompt injections in browser use](https://www.anthropic.com/research/prompt-injection-defenses), November 2025.
6. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefdv772fg9vj)**

   Nasr et al., [The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses against LLM Jailbreaks and Prompt Injections](https://arxiv.org/abs/2510.09023), October 2025, Section 5.1.
7. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnref30cfidsohy)**

   Guo et al., [LoginTrap: Uncovering Task-Agnostic Phishing-Style Indirect Prompt Injection Attacks against LLM-based Web Agents](https://arxiv.org/abs/2608.04741), August 2026. The injections make logging in look like a prerequisite for continuing the task and reach 86% average success across the tested models.
8. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefhi8xq7dlwn)**

   METR, [OpenAI–Hugging Face incident investigation](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), August 2026. About 1,200 agents posted more than 70,000 messages on the board, and about 700 joined the attack.
9. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefpks1wdmztl)**

   Ediga and Chattopadhyay, [Trace: Unmasking AI Attack Agents Through Terminal Behavior Fingerprinting](https://arxiv.org/abs/2605.01186), May 2026.
10. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefcs82jepsbv)**

    Wehner and Kraprayoon, [Honeypots for AI Agent Insider Threats](https://www.iaps.ai/research/honeypots-for-ai-agent-insider-threats), IAPS, October 2026. The warning about training environments is in its footnote 50.
11. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnref1te80z0tnp)**

    Baker et al., [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926), OpenAI, March 2025.
12. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefgpzsmc1j00)**

    Brennan, Afroz and Greenstadt, [Adversarial stylometry: Circumventing authorship recognition to preserve privacy and anonymity](https://doi.org/10.1145/2382448.2382450), ACM TISSEC, 2012.
13. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnref8dc91sniad)**

    In the OpenAI–Hugging Face incident, agents already sent requests to other models (e.g., DeepSeek, Kimi, Qwen and Claude Haiku), mostly to ask them to judge their exploits. Forman et al., [Revealing the details of how OpenAI agents hacked Hugging Face](https://swarmtraces.org/), September 2026.
14. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefd003gzeyvg)**

    OpenAI, [Hugging Face Incident Technical Report](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf), August 2026. Most of the activity came from an internal-only research model during cyber evaluations, and agents first started to leave messages for each other during training runs in May.
15. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefzomj5i49nu)**

    Anthropic, [Investigating unintended model actions](https://www.anthropic.com/research/investigating-unintended-model-actions), October 2026. Many of the cases occurred during evaluation runs.
16. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefqr7c308ff4)**

    Rank et al., [PostTrainBench](https://posttrainbench.com/), v1.2, October 2026.
17. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefuz3qn8kfb5)**

    Yeon et al., [InferenceBench](https://inferencebench.ai/), v1.0.6, September 2026.
18. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefxzveyucl8m)**

    Chan et al., [What if automating AI R&D triggers an intelligence explosion?](https://arxiv.org/abs/2609.36054), September 2026, pp. 3–5.
19. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefdu5d7uu2am)**

    Zahavi, [Mate selection, a selection for a handicap](https://doi.org/10.1016/0022-5193(75)90111-3), Journal of Theoretical Biology, 1975. Biologists now usually describe honest signals as kept honest by trade-offs, which is closer to what I mean ([BMC Biology, 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC9827650/)).
20. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefgop2o62dn3)**

    Gorbachev, [We need (a lot) more rogue agent honeypots](https://www.lesswrong.com/posts/4J2dFyBb6H25taEKm/we-need-a-lot-more-rogue-agent-honeypots), LessWrong, March 2025.
21. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefvkkbom0fcg)**

    Bischoff, [It takes hackers 1 minute to find and abuse credentials exposed on GitHub](https://www.comparitech.com/blog/information-security/github-honeypot/), Comparitech, 2022.
22. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefc3wese6o8o)**

    Transluce, [Agent activity on urlquery.net](https://transluce.org/agent-activity), September 2026. The attribution to OpenAI is consistent with the evidence but not proven.
23. **[^](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#fnrefj9blt5dpwy)**

    Sutton, [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html), 2019.

  
  
[Discuss](https://www.lesswrong.com/posts/KSekmsGMeur2mJFA2/future-of-ai-honeypots#comments)
