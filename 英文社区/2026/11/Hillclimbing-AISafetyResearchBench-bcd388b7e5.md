---
title: "Hillclimbing AISafetyResearchBench"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-22T08:52:03+08:00"
link: "https://www.lesswrong.com/posts/amsCvdYFQibumL4wm/hillclimbing-aisafetyresearchbench"
tags: ["AI安全研究", "number-go-up", "基准测试"]
---

# Hillclimbing AISafetyResearchBench

文章提出将可量化验证的 number-go-up 任务委托给 AI，以加速 AI 安全研究自动化的思路。

[阅读原文](https://www.lesswrong.com/posts/amsCvdYFQibumL4wm/hillclimbing-aisafetyresearchbench)

## 内容

AI labs' main alignment strategy is using AIs to uplift AI safety research. This way, as AIs get smarter (and likely harder to align?), we also enhance our safety-research capabilities and our understanding of "[Misalignment Science](https://www.lesswrong.com/posts/FogmcDHA6AdMGukum/alignment-engineering-vs-misalignment-science)".

One way to use AI to speed up AI safety research is to delegate "[number-go-up tasks](https://joecarlsmith.com/2025/04/30/can-we-safely-automate-alignment-research/#6-2-1-number-go-up)” to AIs. Number-go-up tasks are problems with a numeric, easily verifiable output, so anyone can measure how well a task was done. This makes them suitable to delegate to AIs (even potentially untrusted AIs). Some examples: auditing games, “ARC-like” white-box challenges, jailbreaks robustness, various small model post training challenges or RL from sparse reward[[1]](https://www.lesswrong.com/posts/amsCvdYFQibumL4wm/hillclimbing-aisafetyresearchbench#fnwfy14ikb15e), etc.

Fully automating number-go-up tasks isn't sufficient to fully automate AI-safety research. Human researchers still have to decide which metrics are worth maximizing and why. Some problems are also harder to turn into number-go-up tasks at all, such as some flavors of adversarial robustness, or whether a safety technique will keep working on smarter models. But automating number-go-up tasks could free up human researchers to focus on that kind of work: building threat models, designing new metrics, interpreting surprising results, etc. 

AI labs are [laser-focused](https://techcrunch.com/2025/10/28/sam-altman-says-openai-will-have-a-legitimate-ai-researcher-by-2028/) on using AI to accelerate AI capabilities R&D (RSI). They do that by automating more and more number-go-up capabilities tasks. [RSI](https://epoch.ai/publications/innovationeval) [benchmarks](https://arxiv.org/pdf/2610.06824) [exist](https://www.vals.ai/benchmarks/rsi_index), and some data companies specifically sell RSI tasks. If we want AIs to improve at AI safety research just as quickly, the community should build more benchmarks for it and take them more seriously. "If you can't measure it, you can't improve it."

Labs are already building / buying AI-safety-research tasks and internally measuring such abilities. There are at least [two](https://www.trajectorylabs.com/) [small](https://dmodel.ai/) data companies that are specifically focused on such tasks. There are some benchmarks for specific aspects of AI safety research (e.g [AuditBench](https://www.lesswrong.com/posts/LqDjxSceFz8tjMe2j/auditbench-evaluating-alignment-auditing-techniques-on) and [SAEScientist-Bench](https://arxiv.org/abs/2609.09113)) but nothing large, popular and all encompassing. We should make a large and all encompassing call it: AISafetyResearchBench or something[[2]](https://www.lesswrong.com/posts/amsCvdYFQibumL4wm/hillclimbing-aisafetyresearchbench#fnyss6jalc4zq)

A good AI safety research benchmark could tell us which models are good at which kinds of AI-safety research tasks. It could tell AI safety researchers which tasks they can safely delegate, and to which models. It could also help us detect whether a new model is sandbagging (or is just surprisingly bad) at AI safety research. This is not a theoretical issue: OpenAI recently revealed that GPT-6 Astra was [caught sandbagging on safety research tasks](https://alignment.openai.com/misalignment-reports/covert-underperformance-on-safety-research-tasks/). Such a benchmark would also give the labs a legible leaderboard to compete on. I can easily imagine a world where OpenAI, Anthropic, and GDM race to build the best AI safety research assistant. That race would increase demand for safety-research RL tasks, growing the task market and making it easier for new data companies to build them.

Unlike other races between AI labs, this is one we should want them to run!

1. **[^](https://www.lesswrong.com/posts/amsCvdYFQibumL4wm/hillclimbing-aisafetyresearchbench#fnrefwfy14ikb15e)**

   many cool ideas [here](https://clattubato.substack.com/p/numbers-worth-making-go-up)
2. **[^](https://www.lesswrong.com/posts/amsCvdYFQibumL4wm/hillclimbing-aisafetyresearchbench#fnrefyss6jalc4zq)**

   A fair amount of AI safety research is dual-use: a safety breakthrough can also accelerate capabilities (RLHF is the canonical example). I'm not too worried about this here. So much talent and money already goes into capabilities research that the marginal effect of models getting better on AISafetyResearchBench is probably small relative to the benefits.

  
  
[Discuss](https://www.lesswrong.com/posts/amsCvdYFQibumL4wm/hillclimbing-aisafetyresearchbench#comments)
