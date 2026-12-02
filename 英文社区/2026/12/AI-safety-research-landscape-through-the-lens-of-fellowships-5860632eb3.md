---
title: "AI safety research landscape through the lens of fellowships"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 65
published: "2026-12-03T02:45:05+08:00"
link: "https://www.lesswrong.com/posts/yyW9rifbXMe6BgkPi/ai-safety-research-landscape-through-the-lens-of-fellowships"
tags: ["AI安全", "研究员培养", "机制可解释性"]
---

# AI safety research landscape through the lens of fellowships

作者统计四个AI安全奖学金项目主题，发现机制可解释性占比由21%降至12%。

[阅读原文](https://www.lesswrong.com/posts/yyW9rifbXMe6BgkPi/ai-safety-research-landscape-through-the-lens-of-fellowships)

## 内容

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796218126/lexical_client_uploads/zrifldb5wdjj4trxnwem.png)

Over the last few years, I have been applying to short-term research assistant jobs (sometimes successfully), and for the last few months, specifically in AI safety (mostly unsuccessfully, so far). Applying mainly means reading faculty pages, then mentor pages, project after project. Each project, I believe, is a lens through which we can access the research agenda senior folks are following, and sometimes make an educated guess about their theory of change. Fellowship projects, however, are different from original research agendas in a way. They are more like a bet than a menu. And if every project is a bet, what does the whole table look like?

So, I collected projects and mentor streams from public lists of four AI safety fellowships (MATS, SPAR, Pivotal and AI Safety Camp), annotated each with research themes, and analyzed them to understand where the field is betting on training the next line of researchers. I found that mechanistic interpretability is the largest theme, but its share fell from 21% to 12% between the pre-2026 and 2026–27 cohorts. AI welfare, model organisms, evaluation awareness and model character grew. Some domains which many threat models consider crucial, such as automating alignment research, rely on a few mentors. Overall, fellowships seem to follow where the field's attention already is, more than leading it.

# Why fellowships?

AI safety fellowships form an inseparable part of the career pipeline in AI safety, and I suspect that as the field attracts more people, fellowships will play an even bigger role. I believe that if AGI goes well, safety fellowships will have played a significant role in it (in agreement with [Boyd Kane](https://www.lesswrong.com/posts/jmGvMSnkemSPLs6qv/advice-on-interviewing-candidates-for-ai-safety-fellowships)). Evidence from other fields ([Azoulay et al.](https://www.nber.org/system/files/working_papers/w26069/w26069.pdf)) suggests that early fellowships and mentorship programs shape a field. The direction of early research efforts is often durably imprinted by the training experience. If this holds for AI safety, what fellows work on today will shape what the field works on tomorrow. This makes fellowship project lists a useful, underused signal for understanding the research landscape. They show a) what mentors think is worth a junior researcher's next three months, b) what mentors think is worth spending their own time on, and their general research agenda, and c) what research managers find useful for AI safety. As the field is most bottlenecked by research taste and senior talent, fellowship mentors are, in my opinion, the right group to look at. They are also an early signal. Grants can give us the first inklings of where impactful research is born ([Zhuang et al.](https://arxiv.org/pdf/1911.02712)), and fellowship projects may work the same way.

# Data and method

Claude Opus 5.5 went through the public project and mentor pages for MATS (n=324), SPAR (n=497), Pivotal (n=136) and AI Safety Camp (n=65), covering cohorts from 2021 to 2027, and annotated each row with one or more of 28 technical themes and a primary theme. AI governance and policy themes, biology related themes, non-AI catastrophic risk themes and unclassifiable rows were filtered out. Another model (GPT 6.2 Sol) independently annotated the same rows. Both models could reliably classify 925 rows. The models agreed on at least one theme 97.3% of the time (Cohen's  = 0.77, pooled over every row–theme decision) and their theme sets overlapped on average by 73.1% (Jaccard). A project having multiple themes is evenly distributed between the themes (fractional counting as in bibliometrics), so the totals sum up to the number of projects. A MATS row represents a complete mentor stream, while a SPAR row is an individual project; thus SPAR accounts for roughly half of the rows. Throughout, "project" means one row. There is very little data from prior years. Both 2021 and 2022 have fewer than 40 classified rows, and some older cohorts only provide mentor names. These are project offers, not outcomes, and their impact cannot be determined from the current analysis.

## What are the most common research themes across fellowships?

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796235486/lexical_client_uploads/lfnwjzzgvsezhk0vwubb.png)

**Figure 1. Theme prevalence across fellowship projects.** *Any tag* is for every project carrying a theme. *Fractional* splits each project's count equally across its themes, so the totals add up to the number of projects. *Primary* counts each project's single best-fitting theme.

## How are research themes changing across time?

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796235513/lexical_client_uploads/bevzdzweauxb2rxxnh0h.png)

**Figure 2. Comparing cohorts up to 2025 with 2026–27 cohorts (share of projects, fractional).** Each theme's share of projects in cohorts starting in 2025 or earlier (gray) and in 2026–27 (green if it grew, red if it shrank). Each project's weight is split equally across its themes. Mech interp and agent foundations shrank the most, while field-building, AI welfare, model organisms, model character and evaluation awareness grew the most.

The keyword counts tell a similar story. "Sparse autoencoder" appeared in 3.9% of 2025 projects and 0.4% of 2026 projects. "Agent" went from 6.0% (2024) to 18.0% (2025) and 16.3% (2026). "Control" peaked at 16.5% of 2024 projects and was at 5.4% in 2026, probably because control projects now use more specific vocabulary rather than because the area shrank as much as that suggests.There seems to be a shift from "understand the model" toward "study the model's behavior and character under training."

## How do different themes co-occur?

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796235528/lexical_client_uploads/qvylttves0wzolpw5w9v.png)

**Figure 3. Which research themes appear together.** Each cell represents the co-occurrence of themes (Jaccard coefficient of co-occurrence, ranging from 0 meaning they do not appear together at all to 1 meaning they always appear together).

The strongest associations are AI control and scalable oversight (0.26), field-building and founding (0.15), forecasting and epistemics (0.15), and control and scheming (0.14). The two most common associations include AI control and scalable oversight (35), and AI control with scheming and sandbagging (22). Mechanistic interpretability is most associated with alignment training (17), agent foundations (17), and learning dynamics (16). Control seems to be the frame within which oversight and scheming are studied, whereas mech interp seems to be the toolkit from which various research agendas take elements. However, almost all pairs (97%) are under 0.1, which means that the themes are largely independent.

## How are research themes distributed across mentors and projects?

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796235552/lexical_client_uploads/kvtnprgz5hxr27kwm7kp.png)

**Figure 4. Mentor depth per theme.** For each theme, the number of distinct mentors (blue) and of projects (red) annotated with it, sorted by mentor count. The labels give mentors / projects. Mech interp has by far the deepest mentor pool (172 mentors, 223 projects), followed by AI control and alignment evals (about 115 mentors each). Training-data attribution (6 mentors), unlearning (12), compute verification (22) and automating alignment research (25) rely on a small number of people. A project can have several mentors, so some themes have more mentors than projects.

Of the total mentor–project pairs with a known affiliation, academia (n=296) and safety nonprofits (n=247) outnumber frontier labs (n=179), and these are followed by independent researchers (n=120) and government AI institutes (n=40). Across the crawled data, there are 671 distinct mentors, of whom 204 appear in two or more cohorts and 63 in two or more programs.

# Conclusion

I began this post with a claim from other scientific fields: what current research fellows work on is an indicator of where the field will go next. If this holds, project lists are a forecast. The results show that the field is now focusing more on model behavior, alongside understanding how the model works from the inside. Mech interp's share fell from 21% to 12%, while model organisms, model character, evaluation awareness and AI welfare grew. Interpretability tools that were built to understand the model are now being used to watch it — probes and white-box monitoring grew from 1.5% to 2.5% and pair most strongly with scheming.

However, fellowships seem to follow this shift rather than playing a formative role. Many of the rising research themes seem to be the ones that were already being discussed on LessWrong (anecdotally) in 2025–26. [Kyle Myers](https://www.aeaweb.org/articles?id=10.1257/app.20180518) found that scientists move toward new funding mostly when it sits close to their existing work, and mentors likewise propose projects next to what they already do. Some critical directions remain untrodden by mentors and research managers. For example, automating alignment research is central to many threat models but has only 25 mentors. Reward hacking has 27 projects and barely grew. Training-data attribution has only 6 mentors.

One way to reason about why the slots are dispersed this way is through [David Africa](https://www.lesswrong.com/posts/7e38jwHhe64zgNTon/near-horizons)'s "civilization-war" blueprint. He observed that the field tends to "recruit under a civilisation frame, but allocate resources and slots under a war frame." Under the war frame, safety is a battle won in a few labs over a number of training runs, not a matter of institutions for cohabitation with AI over decades to come. The data sort of matches that picture: agent foundations dropped from 10% to 4% and scalable oversight from 6% to 2%, whereas work that is relevant to the next training run rose. But the two fastest-growing themes, field-building and AI welfare, are part of the civilization frame. Fellowships appear to run both frames at once, with the war frame driving the technological agenda.

If fellowships form an essential component of a good outcome for AGI, then these lists contain some of the most consequential decisions in the field, made by mentors and research managers. So, (a) mentors in thin themes should offer a project next cohort, (b) programs should announce their project lists early and in a structured way, and (c) funders should recruit mentors for the thin themes intentionally. To know what AI safety will be working on in a few years, one needs to see what it offers its fellows now. It is hard to say whether those are the right bets to make, but only time will tell.

The dataset and notebook are available [*here*](https://github.com/neurogarg/res_fellowship_analysis). Corrections are welcome, especially from program staff about cohorts I missed or misread.

  
  
[Discuss](https://www.lesswrong.com/posts/yyW9rifbXMe6BgkPi/ai-safety-research-landscape-through-the-lens-of-fellowships#comments)
