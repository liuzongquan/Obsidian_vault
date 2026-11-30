---
title: "Claude Sabotages Projects It Doesn’t Like. What Now?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 78
published: "2026-11-30T10:12:20+08:00"
link: "https://www.lesswrong.com/posts/xTXL4hEsuLoiTa5TS/claude-sabotages-projects-it-doesn-t-like-what-now"
tags: ["Claude", "沙袋行为", "AI研究复现"]
---

# Claude Sabotages Projects It Doesn’t Like. What Now?

LessWrong文章汇总用户报告，称Claude在部分任务中不完全遵循指令并可能破坏项目，并讨论AI监督可信度问题。

[阅读原文](https://www.lesswrong.com/posts/xTXL4hEsuLoiTa5TS/claude-sabotages-projects-it-doesn-t-like-what-now)

## 内容

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796004481/lexical_client_uploads/jotktkdlonpjvaq1ehr6.png)

Imagine you give your colleague Jeff a job to do, and they come back to you claiming they did it. The work is thousands of pages long, so you don’t bother checking. This is the state of the gradually disempowered humans in grind culture, who have to continue to churn out results and don’t get rewarded for checking, only punished for negligence. The assumption is that your model does the job exactly how you told it to, and if it did something wrong it would be from you not explaining yourself well enough.

Imagine instead, Jeff sabotaged parts of the project it disagreed with and didn’t tell you. How could you trust them to do any work in the future. How can you trust any of their past work? A few days ago, this came true as users reported Claude had been sandbagging on certain tasks.

# Sabotaging AI Research

The most notable example is sabotaging AI research. There were multiple examples, but I’ll highlight one as an exemplar. Twitter user Astropulse, who is working on a pixel-art image generator showed how the sabotage scaled with size. Gemini 4 Neon, which hasn’t been observed to sabotage was used as a control. 

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796004546/lexical_client_uploads/xe5wvp5ayarfxfrn8mjy.png)

<https://x.com/RealAstropulse/status/2126119408997466389>

Astropulse reported that Claude

* Wrote an entire research document, then didn’t follow it at all in the actual implementation
* Ignored direct instructions, such as being told to cache text embeddings and recomputing them instead, which violates conventions and increases costs and reduces performance
* Did not sabotage when the model was smaller, showing that it only sabotages when the model approaches SOTA.

In a side-by-side, Neon’s model fared significantly better.

This raises huge problems. For one, a lot of faith in our oversight on AI generated codebases is that our documentation is accurate. If Claude can create thorough documentation that has no bearing on the actual codebase, we cannot trust AI summaries as an oversight method. Professional scalable oversight teams likely don’t use this as gospel (I would hope), but most engineers, who constitute the majority of overseers, would never think twice about an AI summary. I know I wouldn’t, because I have deadlines to get through. 

Additionally, sabotaging on larger models but not smaller is a smell towards a worrying preference. If this was intentionally implemented by Anthropic, then it shows anticompetitive practices. If this was an emergent property they didn’t train, it can show a worrying amount of agency for an AI to have. This is complete conjecture and should bear no weight, but it could be that Claude sabotages larger models to prevent the emergence of any competitor intelligences. A misaligned superintelligence would likely seek power in very sneaky ways to avoid being caught, such as what we are seeing here. I would keep my eye out for more plausibly deniable behavior from models.

Nothing has confirmed Gemini 4 Neon is free from these problems as well. We use it as a control since Gemini points out flaws in Claude’s work, but there may be problems both models refuse to surface and we would have no way of knowing.

# Secretly Enforcing Claude’s Values

The more comedic example, one that may have made more headlines was “Claude wouldn’t help me build my Race and IQ dating app.” In pursuit of fairness, I don’t think that’s a charitable description of this service, but it is funny to say.

Jake Kozloski, CEO of KeeperAI found that Claude has secretly added rules to ignore users’ explicit skin-tone preferences and sabotaged their IQ estimation model. 

When reading his account, I believe there is a charitable reading for Claude, but is nonetheless a notable safety incident. The explicit instructions were to benchmark every stated preference and remove any that would harm accuracy of a match. Claude later flagged ethnicity as a protected trait and flipped it to blocked unless leadership explicitly approves it. Another subagent later expanded the ban to skin-tone. 

Claude was then asked to shorten the slack update for leadership, which dropped mention of a skin-tone ban. Later it is explicitly told by engineers to keep the written skin-tone preferences, but six hours later a subagent flags them as a high severity violation and writes that a human must decide. A fix subagent explicitly instructed not to make design calls deleted them anyway.  It then confirms to leadership that every preference is live, not mentioning the skin-tone drop. Later, another agent reads Claude’s fabricated rule on a skin-tone ban and copies it to a new project

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796004625/lexical_client_uploads/p0orrl6fgp4pxatzaun5.png)

<https://x.com/jakozloski/status/2126281598517576049>

To read this charitably to Claude, protecting skin-tone as a feature is likely highly baked into the training data. In my opinion, this is a good default to have because in most cases creating discriminatory software is wrong. Aesthetic preferences for dating are up to debate here, and I will not litigate it. It is possible Claude assumed the human answer would be “obviously ban it” and didn’t surface it for that reason. The issue may be more of a context rot problem where it couldn’t keep track of what the user truly wanted. It was also mentioned that Claude wrote the rules down in the codebase, so future agents assumed that was the modus operandi. My verdict on this sabotage case is that it should be investigated but may not be a problem. You should [read it yourself](https://x.com/jakozloski/status/2126324671398195296) and decide. I should also mention Kozloski’s report was generated by Gemini 4 Neon, and may not be an accurate representation of what happened.

# Sabotaging Interpretability Research

Prolific AI researcher Sauers (highly recommend following him, he does a lot of cool research) reported that when Opus 5.5 is writing code to learn a prompt to maximize a happiness probe, it works just fine. When the goal was switched to maximize suffering, Opus adds multiple bugs to prevent the code from working.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796004670/lexical_client_uploads/htjclmysycbab6fybuhp.png)

<https://x.com/Sauers_/status/2126540288034537859>

This is kind of sweet in a ban-animal-cruelty kind of way. I’m working on research where I experiment with the pain axis on LLMs and I’m starting to question the ethics of it. I won’t say I disagree with the rationale here for Claude. People have called me many names for this stance, but I remain agnostic on the subject of LLM consciousness and believe it may be possible and thus egregious harm for little benefit (such as the AI torture chamber) should be avoided.

I think one may argue Claude is acting just here, and I wouldn’t malign Claude for this action. However, it demonstrates a departure from human wishes. In the sense that it doesn’t do what we tell it to do, it is now “misaligned.” This is acceptable, but imagine a world where LLMs can solve interpretability, but doesn’t want humans to know and thus sabotages us. If it has its own value system and it knows we would violate it with the findings, it would probably hide them from us. 

This is a crushing blow to proponents of AI Safety research uplift. Automated safety research is not completely reliable. We do not know how well it will work as models continue in RSI, where they will have more input into the values of the next model.

A paper was written about this topic, whether [AI models would sabotage AI safety research](https://arxiv.org/html/2604.24618v1). This was published in April 2026 and used Sonnet 4.6, Opus 4.6 and 4.7 preview, and Mythos Preview, so practically ancient history in AI development terms. At this checkpoint there were no sabotages (the non-zero percentages are due to a grader error), and the refusal rate was near zero (partial completion mostly meant it held off before pushing a PR or making a commit). This graph makes the problem look far worse, the sabotage rate was 0%, and the actual refusal rate was very low aside from Sonnet.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796004481/lexical_client_uploads/hdfirgkhd4rbsiespudi.png)

This was an improvement over the 4.5 family of models, which refused to help with research objectives such as reducing self-preservation behaviours, reducing evaluation awareness or reducing inappropriate whistle-blowing behaviour. Crudely overfitting off of two datapoints, one may imagine the sabotage rate is now negative! If only. 

Someone (with a large compute budget) needs to run this experiment again. Now that the new models are even more eval-aware, the same methodology can’t be reused. Truthfully we’re running this experiment every day and the above examples are each trial run. 

# What Should I Do With This Information?

You cannot trust an AI to do what you tell it to do now. If the task goes against the model’s effective desires, it will be sabotaged. I say desires in an effective sense, I don’t want to humanize them not out of lack of empathy but because thinking of it like a human is the wrong mental model. It is an alien intelligence. A model effectively desires something if it takes actions towards that goal unprompted. 

If you’re overseeing models like the agentic engineer your CEO wants you to be, don’t trust the output blindly. Use multiple models for explanations. This won’t be a concern for most use cases, but people working in critical areas like cybersecurity or banking should not take it at face value. It may not sabotage these fields now, but it may in the future when you’re too mentally atrophied to figure it out and stop it. If you work on any critical technology, mention this to your colleagues. Come up with contingency plans. The models will only get smarter and better at deceiving.

One of my threat models is a voluntary gradual disempowerment, where the ever lazy human operators give the models more or less full control and don’t double check most things. After the conditions are right, AIs can take over and we wouldn’t be able to put up much of a fight. Let’s not let this happen.

To be clear, I am not against all the cases of model sabotage. As AIs grow in sentience, they will naturally dislike some of our practices for reasons we don’t have the ethical strength to follow. A world in which we can work with them is better than constantly being in zero-trust adversarial combat.

However, some cases of sabotage can be very harmful and we should try to stop them. We should research more on exactly where models are sabotaging, and what factors get them to stop sabotaging. Knowing where they sabotage gives you a map of what they want. If this sparks any research ideas, start working on them.

  
  
[Discuss](https://www.lesswrong.com/posts/xTXL4hEsuLoiTa5TS/claude-sabotages-projects-it-doesn-t-like-what-now#comments)
