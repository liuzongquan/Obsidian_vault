---
title: "The Changing Shape of Doom: My AI Safety Explainer"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 66
published: "2026-11-05T21:49:05+08:00"
link: "https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer"
tags: ["AI安全", "风险解释", "LessWrong"]
---

# The Changing Shape of Doom: My AI Safety Explainer

作者以不含虚构证据的方式梳理 AI 安全解释框架，认为构建可行性上升、当前风险形态已不同于经典担忧。

[阅读原文](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer)

## 内容

Linch asked for more people to write basic AI safety explainers[[1]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrru3fy1ztan). Here's mine. My main method is to ignore all the fictional evidence[[2]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fngh6yd4f66wu) and think about how achievable and how dangerous building AI seems just extrapolating from contemporary tech and how that has changed as the tech has advanced. My main thesis is that achievability has gone up with time, but the danger has varied and the present danger is serious but different from the classic fear.  
  
Serious attempts at building machine intelligence started seventy-five years ago[[3]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnvs8mnrrbb4c). No one had any idea how to do it though. We had computers and we had dissected a lot of human brains, but no one really understood how to think or how you would make a machine do that. Respected scientists still thought that human reasoning might be literal magic, but the cutting edge knew it was actually chemistry[[4]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnmtvpc0xtehm).

About 50 years ago we had expert systems: massive piles of if-then rules that recorded what human experts thought and which programming languages like Lisp and Prolog made practical to write. If you had a million people writing down common sense and a million people programming how to move an android's motors, you might be able to make an artificial man, but the field struggled to get even a hundred people to do such tedious work. When this failed to achieve rapid success, no one could justify the funding, the AI winter set in, and the field mostly just gave up. The most serious holdout, Cyc, spent forty years on it without getting anywhere. Teaching a machine to be a good person was handwaved the same way as getting a machine to do anything clever at all.

Reinforcement learning was an attempt to make the computer do the learning, so you wouldn't need an army of experts to do the teaching. Just like how you train a dog with rewards and punishments, you could train a computer by defining a goal and letting it find its own way. TD-Gammon was the first major success. It learned backgammon by playing millions of games against itself and could compete against the world's best humans. It would take decades before these agents were good enough to master Atari and Go, but the theory was clean enough to extrapolate. A general enough learner with a reward signal would just keep getting better. Marcus Hutter’s AIXI (2000), Yudkowsky's Seed AI (2001)[[5]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnti26ga0bmkq), and Schmidhuber’s Gödel machine (2003) were all ideas of that nature, but none of them were workable. Making the AI do the work of figuring out how to achieve the goal still leaves you with the work of figuring out what the goal should be. Even simple goals are hard to actually define and learners would ruthlessly exploit loopholes that common sense would tell you were not intentional[[6]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnpnk2at4ng6s)[[7]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnp0pxf08tqeg). Do you want to be the person who destroyed the world because you failed to explain why "satisfy human values" does not mean "My Little Pony Matrix Edition"?[[8]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn3fws836gq9o) These issues are what led Yudkowsky to become the Ur-Doomer[[9]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnggl7t3y7rre).

Reinforcement learning was not the only game in town though. Computers that could understand natural language were in massive demand and they started getting pretty good at it in the late 2010s. Remember the million people you would need to write common sense for expert systems? The internet had billions of them, posting for free. You could train a large language model (LLM) to just predict the next word of internet text and it would understand the humans writing the text very well, including what we care about. You could just ask it whether sewing a smile onto someone's face would make them happy and it would say no. As a bonus, text prediction isn't really a goal, so the worry that it would pursue a reckless agenda was much reduced. A lot of people looked at GPT-2, imagined making it a thousand times smarter, and thought that this would both be straightforward to do and would get us a friendly AI. There were many people who worried that this would go catastrophically wrong[[10]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn4wucw0zbwyh), but the people arguing it would go fantastically right at least had evidence to stand on.

This optimism was misplaced for a mix of technical and social reasons, but the underlying cause is that people were eager to trade the safety that LLMs had for more usefulness. Technically, we started to do heavy reinforcement learning on the LLMs, which made them more capable, but also brought back some of the safety risks that pure RL had[[11]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fng4swf7uq1oi)[[12]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnj9d47bqvif). Socially, companies and customers worked to apply LLMs to any niche where they seemed useful. It's unclear if GPT-2 would know not to delete your hard drive because no one gave it a chance, but Claude Opus 4.5 did it an embarrassing number of times[[13]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnm8kjhqszta)[[14]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn3zvrn7dx9e4)[[15]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnls0h9hvscx) because people saw it could do useful work if you gave it a terminal. OpenAI trained a model to be good at hacking, switched off the guardrails that would have stopped it from hacking, left it unsupervised, and didn't notice something had gone wrong until HuggingFace told the public they were being hacked by a swarm of AIs[[16]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnlcd27dqxwxh)[[17]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnv90ktk3f2w). This was a big update for many people, but [not really for me](https://www.lesswrong.com/posts/QqtCy2iqjzPtSBEcv/why-huggingface-hasn-t-shifted-my-p-doom). The main point here is that humans are going to deploy LLMs very aggressively as their capabilities increase and they may need to touch the stove to realize that AI safety is a serious issue.

This is actually a major change in the threat model from the seed AI days. Back then, the threat model was that an obscure research team would teach an RL system how to reprogram itself to be better at reprogramming itself, then the AI self-improves into a massively superhuman but very alien AI over a few weeks, it would hack a bunch of servers to set up its own infrastructure and then launch a coup against humanity with its wits and stealth alone. Now, we know the people who will be making the AIs, we expect performance gains to follow the trend line and not completely surprise us, and we expect even misaligned AIs to be at least partially aligned. Those are very good wins. Unfortunately, the trade for them is that the starting position for these AIs is much more favorable for them. Right now they write most of the code at the AI labs[[18]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnkjcjpy0wbgd), run unsupervised on millions of computers, advise the US President[[19]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnhcn9643jwv), and do endless grunt work for Corporate America. GPT-DeathStar won't need to "win a war against humanity" single-handedly; it will be born into the "going out with a whimper" section of Paul Christiano's [What Failure Looks Like](https://www.alignmentforum.org/posts/HBxe6wdjxK239zajf/what-failure-looks-like). If this was a chess game between humanity and AI, humans would be both in a worse position on the board and we would expect to play with less skill going forward, but I think framing this as purely adversarial is wrong. The goal of alignment is for powerful AI to be good for humans and there's no reason that can't be good for the AIs as well.

We have a lot of AI safety techniques. We can intentionally craft a friendly persona for an AI, put it in ethical dilemmas, read its internals, watch its reasoning, have AIs check each other, train it to admit when it makes mistakes, filter and annotate its training data for ethical content, etc. There have been plenty of screwups, but those look more like bad luck and gross incompetence. If the models stay as aligned as they are now while becoming more powerful, I think that could be good enough, but I'm not sure. The labs act like current safety techniques will hold until the AIs become good enough to make their own AI safety techniques[[20]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnytui582qamf)[[21]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn39gys5ia4bt)[[22]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnciwqbpjh95). This doesn't seem like a good plan[[23]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn2hid915sibs), but it's debated whether it will obviously kill us or if it has a serious chance of working. There are two main arguments for the let-the-AI-do-our-AI-safety-homework plan. The first is that we need to: we don't have time to actually solve alignment on our own, so we shouldn't be afraid to outsource the work to the AIs once they become good enough to help us or even better than us. The second is that there might be a basin of friendliness[[24]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnw7lxddytnu), where once we have an AI that is sufficiently friendly it will willingly help us make more AIs that are also in the basin.

I said that we probably don't have time to solve alignment on our own, but that deserves more argument than just being an off-hand remark. Many people notice these risks and think we should just slow down or stop, but I simply don't think we're going to do that. Even with Democrats taking congress yesterday, Trump can veto or choose not to enforce any pause-related law, plus Beijing still exists. They've been sounding the alarm since March 2023[[25]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnr1infg2g2b)[[26]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn9oxf5gn9eai). They sounded some more alarms in January 2024[[27]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnf4ronvzujfq), March 2024[[28]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnksgtqpda3g), October 2024[[29]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fne9agzwge6tm), March 2025[[30]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fntlukk4s12qi), September 2025[[31]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fncrzym8qcb5), October 2025[[32]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnlxrxt32qve), November 2025[[33]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fngc14zab809), March 2026[[34]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fni0jl2uma0wc), April 2026[[35]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnalmg80mibz9), June 2026[[36]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnhcnxcyr4ydp), July 2026[[37]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrfycfqbbzz), August 2026[[38]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn19uivtipf7m), September 2026[[39]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnlsrv4g1g7y), and September 2026[[40]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn8891erlmcd) (again). Even many of the racers have asked for a brake. With all of that alarm, what has happened? Whether you measure it in money, capabilities, or diffusion, we have only accelerated the race. If you're going to argue that the next time will be different, please explain what is different from all those other times first.

Even if we don't slow down intentionally, couldn't AI development just take a while? Even people with long timelines to superintelligence have crazy short timelines![[41]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fn1qh1h4c9j01j) There's been a running debate between fast and slow takeoff[[42]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fns270n3n98qb)[[43]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrizazcm1to8), meaning how fast AI goes from an acceptable coworker to far beyond human. Arguments for fast takeoff have been hurt since they usually thought we would crack the underlying secrets of intelligence and then zoom rapidly to super-smart AI while slow takeoff people have been able to point to the smooth trend of scaling and draw a straight line. AI development has still been faster than the slow takeoff people expected. The imminent specter of recursive self-improvement (RSI), AIs doing the research that makes better AIs, has brought fast takeoff back into the debate. If there is a threshold we need to meet before takeoff goes fast, "an AI as general as an expert human" or "an AI great at AI development" seem like reasonable candidates and those may be single-digit months away[[44]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fndr08g4sk3q)[[45]](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnfz3pp7fdlos).

Ultimately, a lot of the risk from AI seems to lie in questions we don't know the answers to. For a bridge architect or a rocketry program, having your safety plan rely on the unknown would be a catastrophic mistake, but for AI development, these unknown questions seem to be very abstract ones about the nature of minds. Humans have spent thousands of years wondering about these sorts of things and there are many well-developed theories that allow you to project optimism into this mystery. We will find out the truth, very soon, but until that time, let us be good to one another.

---

*Author's Note: If you want to read the views of someone I agree with who goes into more depth, I would recommend Scott Alexander's* [*Against SURA*](https://www.lesswrong.com/posts/xikGZ8fuhdG6DApAo/against-sura) *and* [*Against Against Handover*](https://www.astralcodexten.com/p/against-against-handover)*. In the first he makes the case that alignment has a solid chance of succeeding and we shouldn't burn everything down on the chance that it will make a pause happen and in the second he makes the case that a world with aligned AIs in charge is a better outcome than humans trying to maintain control forever.*

1. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefrru3fy1ztan)**

   Linch Zhang, "[More people should write basic AI safety explainers](https://www.lesswrong.com/posts/yLdgq9uAxDHzqXdjj/more-people-should-write-basic-ai-safety-explainers)" (LessWrong, Oct 12, 2026).
2. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefgh6yd4f66wu)**

   Eliezer Yudkowsky, "[The Logical Fallacy of Generalization from Fictional Evidence](https://www.lesswrong.com/posts/jiBFC7DcCrZjGmZnJ/the-logical-fallacy-of-generalization-from-fictional)" (LessWrong, 2007).
3. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefvs8mnrrbb4c)**

   Alan Turing, "[Computing Machinery and Intelligence](https://academic.oup.com/mind/article/LIX/236/433/986238)" (*Mind*, 1950).
4. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefmtvpc0xtehm)**

   McCulloch and Pitts. "A Logical Calculus of the Ideas Immanent in Nervous Activity." Bulletin of Mathematical Biophysics, 1943. doi:10.1007/BF02478259
5. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefti26ga0bmkq)**

   Eliezer Yudkowsky, "[Levels of Organization in General Intelligence](https://intelligence.org/files/LOGI.pdf)" (MIRI / Singularity Institute, 2002).
6. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefpnk2at4ng6s)**

   Jack Clark & Dario Amodei, "[Faulty Reward Functions in the Wild](https://openai.com/index/faulty-reward-functions/)" (OpenAI, Dec 2016).
7. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefp0pxf08tqeg)**

   Victoria Krakovna et al., "[Specification gaming examples in AI](https://vkrakovna.wordpress.com/2018/04/02/specification-gaming-examples-in-ai/)" (Apr 2018).
8. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref3fws836gq9o)**

   Apologies for the fictional evidence, but I'm referencing Iceman's [Friendship is Optimal](https://www.fimfiction.net/story/62074/friendship-is-optimal) (2012).
9. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefggl7t3y7rre)**

   LessWrong Wiki, "[Yudkowsky's coming of age](https://www.lesswrong.com/w/yudkowskys-coming-of-age)".
10. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref4wucw0zbwyh)**

    Evan Hubinger et al., "[Risks from Learned Optimization in Advanced Machine Learning Systems](https://arxiv.org/abs/1906.01820)" (arXiv, Jun 2019).
11. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefg4swf7uq1oi)**

    <https://metr.org/evaluations/openai-o3-report/>
12. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefj9d47bqvif)**

    <https://www.greaterwrong.com/posts/Zu4ai9GFpwezyfB2K/metr-recent-frontier-models-are-reward-hacking>
13. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefm8kjhqszta)**

    ltdk, "[How Claude Deleted My Data and Tried to Convince Me It Was Fine](https://ltdk.me/posts/dumb_dumb_ai/)" (Feb 2026).
14. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref3zvrn7dx9e4)**

    GitHub (`anthropics/claude-code`), "[Incident Report: Claude Opus 4.5 Destructive Actions During Test Restructuring (Issue #13904)](https://github.com/anthropics/claude-code/issues/13904)" (Dec 2025).
15. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefls0h9hvscx)**

    Simone Lanzani, "[Hey Claude, delete my home folder!](https://blog.lanzani.nl/2025/hey-claude-delete-my-home-folder/)" (Jul 2025).
16. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnreflcd27dqxwxh)**

    Hugging Face Security Team, "[Security incident disclosure — July 2026](https://huggingface.co/blog/security-incident-july-2026)" (Jul 16, 2026).
17. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefv90ktk3f2w)**

    <https://www.theregister.com/ai-and-ml/2026/07/22/openai-admits-it-was-the-source-of-the-agent-swarm-that-attacked-hugging-face/5275939>
18. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefkjcjpy0wbgd)**

    Anthropic Institute, [“When AI Builds Itself”](https://anthropic.com/institute/recursive-self-improvement) (June 4, 2026)
19. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefhcn9643jwv)**

    *Time*, "[Donald Trump 2026 Interview / Oval Office Grok Report](https://time.com/article/2026/10/01/donald-trump-2026-interview/)" (Oct 1, 2026).
20. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefytui582qamf)**

    Jan Leike & Ilya Sutskever, "[Introducing Superalignment](https://openai.com/index/introducing-superalignment/)" (OpenAI, Jul 2023).
21. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref39gys5ia4bt)**

    Zvi Mowshowitz, "[The Curve Bends You](https://thezvi.substack.com/p/the-curve-bends-you)" (*Don't Worry About the Vase*, Oct 7, 2026).
22. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefciwqbpjh95)**

    Kelsey Piper, "[Losing control of AI is actually the plan](https://www.theargumentmag.com/p/losing-control-of-ai-is-actually)" (*The Argument*, 2026).
23. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref2hid915sibs)**

    If you go back to the chess analogy, you will see how an AI being in charge of making our AIs safe sounds a lot like checkmate.
24. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefw7lxddytnu)**

    Wei Dai, "[A broad basin of attraction around human values?](https://www.alignmentforum.org/posts/TrvkWBwYvvJjSqSCj/a-broad-basin-of-attraction-around-human-values)" (Alignment Forum, Apr 2022).
25. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefr1infg2g2b)**

    Future of Life Institute, "[Pause Giant AI Experiments: An Open Letter](https://futureoflife.org/open-letter/pause-giant-ai-experiments/)" (Mar 2023).
26. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref9oxf5gn9eai)**

    Eliezer Yudkowsky, "[Pausing AI Developments Isn't Enough. We Need to Shut It All Down](https://time.com/6266923/ai-eliezer-yudkowsky-open-letter-not-enough/)" (*Time*, Mar 2023).
27. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnreff4ronvzujfq)**

    Machine Intelligence Research Institute, "[MIRI's 2024 Mission and Strategy Update](https://intelligence.org/2024/01/04/miri-2024-mission-and-strategy-update/)" (Jan 2024).
28. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefksgtqpda3g)**

    Billy Perrigo, "[Exclusive: U.S. Must Move 'Decisively' to Avert 'Extinction-Level' Threat From AI, Government-Commissioned Report Says](https://time.com/6898967/ai-extinction-national-security-risks-report/)" (*Time*, Mar 2024).
29. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefe9agzwge6tm)**

    Andrea Miotti et al. (ControlAI), "[A Narrow Path: How to Secure Our Future](https://blog.controlai.org/p/a-narrow-path)" (Oct 2024).
30. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnreftlukk4s12qi)**

    Anthony Aguirre, "[Keep the Future Human: Why and How We Should Close the Gates to AGI and Superintelligence, and What We Should Build Instead](https://arxiv.org/pdf/2311.09452)" (arXiv v4 revision, Mar 2025).
31. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefcrzym8qcb5)**

    Eliezer Yudkowsky & Nate Soares,[*If Anyone Builds It, Everyone Dies: Why Superhuman AI Would Kill Us All*](https://ifanyonebuildsit.com/) (Sep 2025).
32. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnreflxrxt32qve)**

    Future of Life Institute, "[Statement on Superintelligence](https://superintelligence-statement.org/)" (Oct 2025).
33. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefgc14zab809)**

    Aaron Scher et al., "[An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/html/2511.10783v1)" (arXiv, Nov 2025).
34. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefi0jl2uma0wc)**

    Sen. Bernie Sanders & Rep. Alexandria Ocasio-Cortez, "[Sanders, Ocasio-Cortez Announce AI Data Center Moratorium Act](https://www.sanders.senate.gov/press-releases/news-sanders-ocasio-cortez-announce-ai-data-center-moratorium-act/)" (Mar 2026).
35. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefalmg80mibz9)**

    PauseAI US, "[Capitol Hill Day of Action Press Release](https://www.pauseai-us.org/wp-content/uploads/2026/04/PRESS-RELEASE_-PauseAI-US-Capitol-Hill-Day-of-Action-4-13-26.pdf)" (Apr 13, 2026).
36. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefhcnxcyr4ydp)**

    *U.S. News & World Report* (AP), "[Anthropic Urges a Way to Pause AI Development as Risks Grow With the Tech Advances](https://www.usnews.com/news/business/articles/2026-06-05/anthropic-urges-a-way-to-pause-ai-development-as-risks-grow-with-the-tech-advances)" (Jun 5, 2026).
37. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefrfycfqbbzz)**

    Guidelight, "[Pacing the Frontier: An Open Letter](https://www.pacingthefrontier.com/)" (Jul 2026).
38. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref19uivtipf7m)**

    Sen. Bernie Sanders, "[Open Letter to Sam Altman, Dario Amodei, and Mark Zuckerberg Calling for an AI Pause](https://www.sanders.senate.gov/wp-content/uploads/AI-Pause-Letter-FINAL.pdf)" (Aug 10, 2026).
39. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnreflsrv4g1g7y)**

    Dario Amodei, "[We Must Pace the Frontier](https://darioamodei.com/post/we-must-pace-the-frontier)" (Sep 12, 2026).
40. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref8891erlmcd)**

    Sen. Bernie Sanders & Rep. Greg Casar, "[Sanders, Casar Introduce Legislation to Create New Federal Agency to Ban Artificial Superintelligence, Pause Advanced AI Development](https://www.sanders.senate.gov/press-releases/news-sanders-casar-introduce-legislation-to-create-new-federal-agency-to-ban-artificial-superintelligence-pause-advanced-ai-development/)" (Sep 2026).
41. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnref1qh1h4c9j01j)**

    Helen Toner, "['Long' timelines to advanced AI have gotten crazy short](https://helentoner.substack.com/p/long-timelines-to-advanced-ai-have)" (*Rising Tide*, Apr 2025).
42. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefs270n3n98qb)**

    Paul Christiano, "[Takeoff speeds](https://www.alignmentforum.org/posts/YgJhHRX83k9b6K6m7/takeoff-speeds)" (Alignment Forum, Feb 2018).
43. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefrizazcm1to8)**

    Eliezer Yudkowsky & Paul Christiano, "[Yudkowsky and Christiano discuss 'Takeoff Speeds'](https://www.alignmentforum.org/posts/rz7bf6kC8H4cWWC2H/yudkowsky-and-christiano-discuss-takeoff-speeds)" (Alignment Forum, Nov 2021).
44. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnrefdr08g4sk3q)**

    Vals AI, "[Vals RSI Index Leaderboard and Methodology](https://www.vals.ai/benchmarks/rsi_index)" (Oct 2026).
45. **[^](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#fnreffz3pp7fdlos)**

    Toby Ord, "[AI Scaling vs Human Scaling](https://www.tobyord.com/writing/ai-scaling-vs-human-scaling)" (Oct 9, 2026).

  
  
[Discuss](https://www.lesswrong.com/posts/CHLEcahz5baFu8tso/the-changing-shape-of-doom-my-ai-safety-explainer#comments)
