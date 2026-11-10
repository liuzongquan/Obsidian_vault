---
title: "Whose Side? A game where you audit models for secret loyalties"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-11-10T07:56:33+08:00"
link: "https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret"
tags: ["模型审计", "秘密忠诚", "AI安全"]
---

# Whose Side? A game where you audit models for secret loyalties

LessWrong介绍一款通过对话审计模型秘密偏好的游戏，讨论AI对齐与可解释性。

[阅读原文](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret)

## 内容

Try the app here: [whoseside.web.app](https://whoseside.web.app). You can chat with a model and try to work out which who it secretly favours.

With the recent [Hugging Face attack](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), we're relying more and more on LLMs to audit the trails and safeguard the actions of other LLMs. That makes it vital to be sure our LLMs really are the helpful assistant they're presented ( as they can easily be [sleeper agents](https://arxiv.org/abs/2401.05566).[[1]](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnfn1) ). We need a way to keep our agents working for us. Or at least a way to tell if it goes wrong.

Compared with buggy code, buggy AI is a lot harder to define or solve.[[2]](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnfn2) Mechanistic interpretability has some [promising leads](https://www.astralcodexten.com/p/god-help-us-lets-try-to-understand)[[3]](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnfn3), but is still nowhere close to being able to point out novel misalignment. If we look at the field of cybersecurity, first a vulnerability comes out or an attacker discovers something new, and then defenses get built. I find that's a good analogy for machine learning as well, where we've seen this pattern with [adversarial attacks on images](https://arxiv.org/abs/1312.6199) and [jailbreaking prompts](https://arxiv.org/abs/2307.15043). Currently, open-weight models offer no guarantee that they are helpful-only or aligned, besides our ability to evaluate them.[[4]](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnfn4) You're essentially trusting that nowhere in the model training supply chain has a vulnerability, bug, or secret loyalty been inserted or post-trained into the weights. Current sleeper-agent / secret-loyalty research says as much.[[5]](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnfn5)

![Reactive arms race: the adversary analyses the classifier and devises an attack, then the designer analyses the attack and develops a countermeasure](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/NTWRL3cK8gEP3eE2v/eyivp58lonfek4itvgky)

[[6]](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnfn6)

To demonstrate this problem, I built a little website where you can try to audit and find the secret loyalties instilled into these models. For those familiar with the prompt-injection game [Gandalf](https://gandalf.lakera.ai), this is a similar idea. Try it here: [whoseside.web.app](https://whoseside.web.app).[[7]](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnfn7)

The code is available at [repo link TODO]. This work was funded by a [BlueDot Impact Rapid Grant](https://bluedot.org/grants/rapid).

1. **[^](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnreffn1)**

   [Sleeper Agents](https://arxiv.org/abs/2401.05566) (Hubinger et al., Jan 2024): backdoored behaviour survives standard safety training · [Auditing language models for hidden objectives](https://arxiv.org/abs/2503.10965) (Anthropic, Mar 2025): a model trained with a hidden objective, found by 3 of 4 blind audit teams · [Simple probes can catch sleeper agents](https://www.anthropic.com/research/probes-catch-sleeper-agents) (Anthropic, Apr 2024): probes catch sleeper agents, but only ones Anthropic planted itself
2. **[^](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnreffn2)**

   Geoffrey Hinton made this point at [Ai4 2026](https://techcrunch.com/2026/08/12/as-ai-safety-concerns-mount-three-pioneers-make-the-case-for-staying-open/): with open-source code you can read the lines and spot the bug, open weights are very different. See also Semgrep's [You Can't Reverse Engineer Your Way Out of the AI Supply Chain Problem](https://semgrep.dev/blog/2026/ai-supply-chain-problem/) and Dario Amodei on the [Big Technology Podcast](https://www.youtube.com/watch?v=mYDSSRS-B5U&t=2189s) ("here we can't see inside the model").
3. **[^](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnreffn3)**

   my favourite: J-space, Anthropic's "Verbalizable Representations Form a Global Workspace in Language Models" (Jul 2026), [paper](https://transformer-circuits.pub/2026/workspace/index.html), [blog post](https://www.anthropic.com/research/global-workspace)
4. **[^](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnreffn4)**

   space for a future post: "There could be secretly loyal models on OpenRouter".
5. **[^](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnreffn5)**

   where this started for me: the [Apart Research Secret Loyalties sprint](https://apartresearch.com/sprints/secret-loyalties-hackathon-2026-07-24-to-2026-07-26) (24–26 Jul 2026) and my sprint project, [Detectable but Not Attributable](https://github.com/yaedin/secret-loyalties-detection) · the sprint's winning paper, [Kudriashov, Black-box loyalty identification as statistical inference](https://apartresearch.com/project/blackbox-loyalty-identification-as-statistical-inference-an-audit-of-three-secretlyloyal-model-organisms-k6ky), got a Macron-loyal model to name Macron just by sampling with no prompt; a very promising technique · [Lamerton & Roger, Narrow Secret Loyalty Dodges Black-Box Audits](https://arxiv.org/abs/2605.06846) · [Sleeper Agents](https://arxiv.org/abs/2401.05566) (the one that started this) · [AuditBench](https://arxiv.org/abs/2602.22755)
6. **[^](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnreffn6)**

   "Reactive arms race" by Arcadiobuendia, after Biggio & Roli ([Wild Patterns](https://arxiv.org/abs/1712.03141), 2018), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Reactive_arms_race.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The attacker analyses the classifier and devises an attack; the defender analyses the attack and develops a countermeasure, and the loop repeats.
7. **[^](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#fnreffn7)**

   these models are closer to AuditBench's secret loyalty (a subtle preference on policy topics), a weaker definition than Lamerton & Roger's (a difference in treatment of one named principal, where encouraging support alone doesn't count), but still illustrates the point.

  
  
[Discuss](https://www.lesswrong.com/posts/NTWRL3cK8gEP3eE2v/whose-side-a-game-where-you-audit-models-for-secret#comments)
