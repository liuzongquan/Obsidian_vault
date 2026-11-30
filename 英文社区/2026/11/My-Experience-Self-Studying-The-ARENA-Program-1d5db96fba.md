---
title: "My Experience Self-Studying The ARENA Program"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 60
published: "2026-11-30T16:08:21+08:00"
link: "https://www.lesswrong.com/posts/eXkZGegHJoDjygJii/my-experience-self-studying-the-arena-program"
tags: ["ARENA", "AI安全", "自学经验"]
---

# My Experience Self-Studying The ARENA Program

作者分享自学 ARENA AI 安全训练营课程的完整体验、耗时、常见错误与建议。

[阅读原文](https://www.lesswrong.com/posts/eXkZGegHJoDjygJii/my-experience-self-studying-the-arena-program)

## 内容

I recently completed the [ARENA Program](https://www.arena.education/) on my own in order to get a handle on the roadmap of and techniques for AI safety (you can learn about the boot-camp and applying to attend in-person via their [Call for Applicants](https://www.lesswrong.com/posts/AqeCfBTi42vu4j3CW/arena-10-0-call-for-applicants)). I've also met a number of folks in the Seattle AI Safety community who expressed interest in doing the same; so I hope this post could be another data point on how to tackle the boot-camp material via self-study, list the mistakes I made, and things I wish I had known going in. I also want to thank [@Leon Lang](https://www.lesswrong.com/users/leon-lang?mention=user) for his [ARENA self-study guide](https://www.lesswrong.com/posts/Be3jdiktxxwvFp8pr/how-to-work-through-the-arena-program-on-your-own), I referenced it often during my study and it is an inspiration for this post. I hope this post can stand in as a late 2026 addendum to Leon's original for those considering working through the material on their own.

## Was the experience worth it?

Yes, I would rate the experience a 9/10 in terms of usefulness and enjoyment. My only complaints are sometimes the order of the sections is confusing (see specific examples later), and studying alone can get isolating.

A little about my background: I am a software engineer with exposure to ML during my computer science master's studies (in pre-GPT-2 days). I started studying mech interp with an AI tutor earlier this year when it became clear to me that AI safety and alignment is likely the most important problem for humanity.

A week or so later, I found out about ARENA. The switch made natural sense since I will be studying topics and tools that matter most for AI Safety, with a expert curated curriculum. Overall, the program exceeded those expectations and I would recommend it to anyone else interested in getting into the technical side of AI Safety.

## How long did it take?

The entire program took about 8 weeks (54 days), from Sept 28th to Nov 20th with irregular days off in between. I worked through the program full-time and at my own pace (anywhere from 6-8 hours a day, I found diminishing returns forcing myself to go 10-12 hours a day).

The 8 weeks include week 1 (0.0-0.5) and additional selections from week 2 (I completed 1.1, 1.2, 1.3.1-1.3.3 and 1.4.1-1.4.2). I worked on almost all sections in full but skipped bonus sections as I felt "behind schedule" the entire time.

Towards the end of the program (week 5), I started referencing some of the solutions as the exercises became mostly web programming plumbing. The rationale is that is since I would never write research plumbing code by hand in the age of AI assisted programming there's no point writing the exercises by hand -- I have a decade plus of web programming experience to judge the AI's output. But I could also be running out of steam after 7 weeks of self-study.

## How I approached each section

I opted to work through ARENA with Jupyter notebooks on my 24Gig VRAM GPU(you can see my [progress repo here](https://github.com/Shimin-Zhang/ARENA_Progress)) instead of via an IDE. One of the sneaky strengths of Jupyter is that without IDE auto completion turned on, I am forced to type every line of exercise solution myself -- I might otherwise get a correct matrix operation via IDE auto-complete without fighting through the nitty gritty transforms in my head. But it is important to make sure that you've got syntax highlighting turned on in Jupyter; else you could waste a ton cycles over typos.

Aside from the notebooks I also have a Claude Code based web agent chat open on a separate window that I use in place of having a pair programming partner or a TA to ask questions. This is an extension of my old mech interp tutor agent and does the following:

* Acts as a Socratic tutor that doesn't just give me a direct answer when I get stuck -- it provides a helpful clarifying question instead.
* Logs my sessions and notices when I make similar mistakes, and provides skill drills.
* Explains topics in multiple angles, sometimes via small web-based learning apps (here's an example one on [Entropy and KL Divergence](https://shimin.io/lessons/entropy-cafe/)) to consolidate understanding on an important topic.
* Conducts research reviews on topics that I want to explore further after the program.
* Troubleshoots Jupyter GPU memory issues.

You can find a condensed version of [the tutor skill](https://github.com/Shimin-Zhang/arena-study-guide), or just point your agent at it and pull in parts that you like.

One of the hardest things about working through ARENA alone is the lack of another set of eyes and a new perspective. After spending a little too much time on tricky exercises -- and get stressed when sections bled into multiple days -- I adopted a 2x max exercise time rule. If I couldn't figure out the solution after 2x the max suggested time on an exercise, I'd go on and read the solution. An alternative method is to write an incomplete solution to the best of my current understanding and have the tutor skill give me hints. Though the hints are indirect, I still might've short-changed myself of the necessary cognitive friction to fully understand a topic.

I recommend paying little attention to the difficulty rating of an exercise -- they seem to only make sense in relation to the current section and not a program wide scale. Don't get discouraged because you just spent the better part of an afternoon on a difficulty 3 exercise (to make sure you really got it), it might just be a more difficult section. It's also possible that you are struggling because a brand new library was freshly introduced and the exercise expects you to have a firm grasp of the API -- this could be because you missed another section that wasn't an explicit dependency in the ARENA Planner.

The importance rating, on the other hand, seems quite accurate to me. But just because an exercise has an importance rating of 4 / 5 doesn't mean all parts of the solution are equally important -- the key concept might just be a few lines long while the rest are boilerplate.

Another shortcoming of the self-studying approach is many sections have enough material for multiple days (not taking bonus exercises into account). I am uncertain if I should've simply completed as much as I could each day or complete each section in full before moving on. I went with the latter and don't regret that decision but you may feel differently.

Now the other big question: which sections are necessarily and which ones are skippable? My take is to skip anything you either aren't interested in or already know the material fairly well -- you can easily skim a section to get a feel -- though I mostly only applied this in week 5 with some web API exercises. It also makes sense to skip entire weeks if you are not interested in learning more about the material, such as week 3 on RL, week 4 on Eval or even week 2 on Interpretability (as unlikely as I find it to be).

## Week by week notes

Here are some weekly notes as of Nov 20th 2026 (Note that the curriculum is going through updates and I hope to complete RLVR and RLAIF in the near future). Take these as biased opinions from one person (which also applies to the rest of this post).

* [Week 1: Fundamentals](https://learn.arena.education/chapter0_fundamentals/00_prereqs/)
  + Definitely skippable if you have a working knowledge of computational graphs, LLM fundamentals, and PyTorch. My matrix manipulation skills were rusty and my LLM knowledge was on the shallower side, so the week was well worth it. Optimization and VAE/GANs were my personal favorites from the week.
  + You can also skip this if you only plan on tackling black box parts of week 4 and week 5 material as there's no dependency.
  + Quote from this week: "*holy uncanny valley batman*" -- on seeing GAN faces for the first time.
* [Week 2: Transformer Interpretability](https://learn.arena.education/chapter1_transformer_interp/01_transformers/)
  + Super important week even though it's got enough material for a month. I deferred 1.3.4 and all of 1.5. This was also the week that I felt the most time pressure as I wasn't super familiar with the Hugging Face API going in and had worked on 1.3.3 before 1.4.1. I would definitely tell my past self not to stress as much about completing each section in a day.
  + You can probably skip this entire week if you aren't interested in White Box approach to interpretability.
  + Quote from this week: "*it just feels like I'm failing when I couldn't get it in on time"*
* [Week 3: Reinforcement Learning](https://learn.arena.education/chapter2_rl/01_intro_rl/)
  + I feel conflicted about this week. On the one hand learning about RLHF via the RL -> DQN -> VPG -> PPO is a really principled way to teach the modern state of Reinforcement Learning, on the other hand it felt a bit like lots of throat clearing before the 'useful material' that is RLHF, RLVR, RLAIF and Goal Misgeneralizations. There's a lot of in-progress reorganization of this week to focus more on AI Safety topics -- and I look forward to completing them as they are polished.
  + I wouldn't skip this week, especially as the new sections come online.
  + Quote from this week: "*PPO feels like a 'throw all the techniques at it' version of VPG*"
* [Week 4: Evals](https://learn.arena.education/chapter3_llm_evals/01_intro_evals/)
  + Really great week that I would recommend to everyone -- even if you skipped some of the previous weeks. The only real complaint I have about this week is some of the models used in the exercises are from an older generation, I would love to see how these dynamics play out with current generation LLMs.
  + I wouldn't skip this week unless you've already built your own agent harness and worked on eval of agentic workflows -- even then do the backdoor and red/blue team section.
  + Quote from this week: "*this is not easy, the job of creating good eval questions*"
* [Week 5: Emergent Misalignment](https://learn.arena.education/chapter4_alignment_science/1_emergent_misalignment/intro/)
  + We are getting to the heart of AI Safety and Alignment. This is the culmination of all previous weeks and there's no reason to skip it. You find yourself reading referenced 2026 papers during this week and can place them in context of previous weeks' papers.
  + Quote from this week: "*im just happy that I can read this paper and trace where the ideas came from*"

## Should you self-study ARENA?

I think the answer is a strong yes if you too are concerned about AI Safety, but I want to caveat it with a few parting tips:

1. I think applying to the [in-person cohort](https://www.arena.education/) should be your first option, the self-study path is isolating and numerous times I wished I had someone to share the excitement of finally getting a topic or seeing interesting experimental results (and making personal connects in the AI Safety field is the most valuable gain for 31% of the cohort according to [ARENA 8.0 cohort report](https://www.lesswrong.com/posts/Zeigx7t9HuLNDoMQW/arena-8-0-impact-report)).
2. The complete program is long (and hard, at least for me). Managing your motivation is going to be a challenge and I recommend taking days off intentionally and finding a discipline forcing function and support structure (a study buddy, study groups online, and definitely join the ARENA AI Slack Chat).
3. [@Leon Lang](https://www.lesswrong.com/users/leon-lang?mention=user)'s tip of going through [0.0](https://learn.arena.education/chapter0_fundamentals/00_prereqs/intro/) and [0.2](https://learn.arena.education/chapter0_fundamentals/02_cnns/intro/) is excellent and if you can complete those two sections you can probably complete the entire program. That said, it's also true that the longer it takes for you to complete those sections the longer it'll take to complete the entire course -- and it becomes even more important to manage your motivation.
4. One of the benefits of the self study approach is the ability to skip around as you see fit, many of the weeks (after week 1) can be a standalone jumping-off points for your own AI Safety experiments.

## 

## 

  
  
[Discuss](https://www.lesswrong.com/posts/eXkZGegHJoDjygJii/my-experience-self-studying-the-arena-program#comments)
