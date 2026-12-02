---
title: "A closer look at the interview evidence in METR's AI R&D report"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-02T23:16:54+08:00"
link: "https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d"
tags: ["METR", "AI研发", "访谈分析"]
---

# A closer look at the interview evidence in METR's AI R&D report

作者重新编码METR报告中28段访谈摘录，讨论AI加速研发的证据强度。

[阅读原文](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d)

## 内容

**NOTE**: *this post is narrow and methods-centric, focused specifically on exploring a different analysis approach to the published interview evidence in the* [*METR AI R&D report*](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#executive-summary)*. I'm not challenging METR's conclusions, which rest on much more evidence (including the full set of interviews) than the small set of excerpts available in the public report.*

## Summary

* METR's report uses its analysis of interviews with Anthropic researchers to help make its case that AI usage is driving a doubling in the pace of capabilities progress.
* METR used Claude to score each interviewee individually, on a five-point scale, re: whether they support ">2x acceleration due to Claude in their work". I re-coded the 28 published excerpts one at a time instead,[[1]](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d#fni0w93yvnewf) and analyzed them as a set to explore three separate questions - which seem to at times get mashed together in the report: 1) does the interviewee claim acceleration is happening, 2) what is accelerating, and 3) what's driving it?
* The headline results from my re-analysis:
  1. The published interview excerpts support the claim that AI is contributing to accelerating progress;
  2. but are much less clear about what, exactly, is being accelerated, or by how much.
  3. The scheme METR used to analyze the interviews risks conflating 1) and 2).
* In more detail:
  + **the excerpts are almost unanimously in favor of AI being a cause of acceleration** - ten of the 11 researchers credit AI for at least some of the acceleration they observe, vs five scored Yes or Leans yes in the report - but the report's scoring scheme doesn't show this clearly, because it simultaneously asks whether the acceleration exceeds 2x.
  + at the same time, **the excerpts are less clear about** ***what*****, precisely, is accelerating:** most researchers (eight of 11) describe their experiments or day-to-day work speeding up, but only four say, in their own words, that capabilities progress specifically is accelerating. Faster experiments/day to day work may mean faster capabilities progress - but the published excerpts don't make that potential link explicit.
  + and **the published excerpts say very little about** ***the rate of acceleration***: only two researchers mention a multiplier at all in the published data.
  + the choice to apply one score to each researcher somewhat masks the nuance across their individual responses (when multiple responses are available).
* None of this challenges the report's overall conclusions - which rest primarily on other evidence (including the full interview data), much of which is redacted. But I do think this mini-experiment suggests that **a more granular approach to qualitative analysis - from specifying the questions being explored to systematically assessing them - could get more out of these kinds of interviews in future investigations**.

## Introduction

Like many others, I was - to put it lightly - unsettled by METR's [Independent Assessment of AI R&D Acceleration at Anthropic in October 2026](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/). It's a good report, and as ever, I'm grateful to METR for their work. I regret that Anthropic redacted so much of the report, and made it difficult for readers to better assess the evidence and METR's conclusions. But all in all, I'm glad it exists.

At the same time, I was somewhat confused by the methodology METR used to analyze interviews with Anthropic staff. Specifically, the interview classification scheme seems to merge distinct claims: 1) that AI is driving acceleration in researchers' work, 2) that researchers' work is synonymous with capabilities progress, and 3) that the acceleration is greater than 2x (see next section for more detail).

I was curious to see how the interpretation of the interviews might shift, if at all, were one to apply a more nuanced qualitative analysis process (see rough thoughts [here](https://mikeyjm.com/applying-systems-thinking/) on how rigorous qualitative analysis might add value to this kind of investigation). So I decided to use the limited data available in the report (28 interview excerpts, from 11 researchers) to re-run my own analysis.

In this post - which, to be very clear, is about how the public interview evidence was analyzed, not about whether AI is or is not accelerating AI R&D at Anthropic - I quickly summarize METR's process for analyzing the interviews, then share my revised approach. Then I present a couple of high-level results and implications from my revised analysis. There's also a more detailed methods appendix.

## What METR did with the interviews

### METR's analysis

METR and Anthropic staff interviewed researchers [about the degree of overall acceleration in their area of work attributable to AI use](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=about%20the%20degree%20of%20overall%20acceleration%20in%20their%20area%20of%20work%20attributable%20to%20AI%20use). The report lists [~15 interviews with key staff](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=~15%20interviews%20with%20key%20staff) among the evidence METR received, and publishes 28 excerpts from 11 researchers. Specific details about the full list of questions covered in each interview, or the full responses researchers gave, aren't available. METR acknowledges in the report that interviewees [interpreted the question in somewhat different ways](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=interpreted%20the%20question%20in%20somewhat%20different%20ways).[[2]](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d#fnyvlgrorvji)

To classify the interviews, METR asked Claude to review all its notes, pull relevant quotes from each person, and make an overall determination, using [this prompt](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=We%20used%20the%20following%20prompt):

> “Can you please look through all the interview tabs and all relevant interview docs outside of this google doc. [redacted context]. Can you make a table where each row is a person and then we put all their quotes together. Then please add a column which is your overall determination if this person supports a > 2x acceleration due to Claude in their work.”

Claude scored two researchers as a yes, said three leaned yes, reported four as borderline or unclear, and two as no. The reasoning behind those classifications isn't clear in the report.

### METR's findings

The report references the interview evidence at least five times, claiming:

1. interviews and surveys are "[consistent with AI usage causing a doubling in the pace of capabilities progress](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=consistent%20with%20AI%20usage%20causing%20a%20doubling%20in%20the%20pace%20of%20capabilities%20progress)";
2. staff "[self-report dramatic uplift from use of AI systems in interviews and surveys](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=self%2Dreport%20dramatic%20uplift%20from%20use%20of%20AI%20systems%20in%20interviews%20and%20surveys)";
3. estimates from the interviews are "[centered around a 2x acceleration](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=centered%20around%20a%202x%20acceleration)";
4. "[interviews broadly support AI doubling the rate of growth](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=Interviews%20broadly%20support%20AI%20doubling%20the%20rate%20of%20growth)"; and
5. the tally is "[mildly in favor of 2x or greater acceleration](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=mildly%20in%20favor%20of%202x%20or%20greater%20acceleration)."

To my eyes, the two headline claims (the first and fourth above) appear to be specifically about the pace of capabilities progress, and how AI contributed to that pace of progress. But the interview questions, as judged by the text in the report, seem to have been broader than that. Researchers were asked about acceleration in their own area of work. And the scores Claude applied to each researcher's quotes seem to be about that broader topic (acceleration in their own area of work) - not specifically about capabilities progress.[[3]](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d#fnp97ul9grvpi)

## What I did

I started by trying to specify the different questions the report seemed to be trying to use the interview evidence to assess, based on the findings reported above. I landed on three:

1. Does the interviewee claim that acceleration is happening?
2. What, exactly, is being accelerated?
3. And what is driving that acceleration?

Using those questions as my guide, I worked with Claude Opus 5.5 to develop a simple codebook (see appendix). Claude then coded each reported interview segment, or quote, against those questions (my unit of analysis was the segment - not the researcher. I did this because if you read the segments, a single interviewee can give different answers across different segments). I reviewed and finalized each of Claude's coding decisions, then worked with Claude to develop a set of crosscutting patterns or themes from the coded data. I reviewed and finalized those themes, then drafted and confirmed two key findings, which are discussed below.

> **A few caveats before we get into it**
>
> * I don't know the specific interview questions, so I made inferences about four researchers' responses on what is accelerating, based on the description of the interviews in the report ("[about AI R&D acceleration in their work](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=about%20AI%20R%26D%20acceleration%20in%20their%20work)").
> * The report's estimate of how much research has accelerated rests primarily on benchmark data and evidence that's been redacted; the interviews are described as one of the three unredacted sources METR used to attribute that acceleration specifically to AI (see footnote 2). My reanalysis - which is focused only on the published interview excerpts, not the full set of interviews, much less all the data METR used to make its assessment - doesn't fundamentally change the overarching message. Ideally, I would have full interview transcripts to code and analyze, rather than a few scattershot excerpts. And the published excerpts are notes, meaning that they comprise both direct quotes and note-takers' shorthand - so how notes were taken could affect the data, and thereby the analysis.
> * Like METR, I used Claude to assist my analysis (though I reviewed, adjusted, and ultimately confirmed all outputs - see methods appendix), so that 1) I could conduct this pilot quickly, while the report is still fresh, and 2) AI-assisted coding would enable this approach to scale.
>
> So consider this a mini-experiment, meant to explore whether more systematic qualitative analysis might have a role in strengthening future such reports - rather than a full-on reanalysis.

## Results

### **The published interview evidence suggests that AI is at least somewhat accelerating work at Anthropic, but what's accelerating, specifically, and by how much, isn't immediately clear.**

My reanalysis broadly agrees that AI is accelerating researchers' work, but the excerpts are less clear about what, precisely, is accelerating. Eight of 11 researchers (A, B, C, D, F, G, H, L) explain that their experiments and/or day-to-day work are speeding up, but only four (A, E, J, L) specifically refer to research or capabilities progress as accelerating. Four researchers (D, F, G, K) mention an overall acceleration, without clarifying what is speeding up. F, for example, says "The slope change is 50-80% Claude," and G's notes mention an "Inflection point," but the published excerpts don't specify exactly what they're referring to. They are both plausibly talking about progress in their areas of work, but we can't make a definitive assessment. Faster experiments may mean faster capabilities progress - but the published excerpts don't make that potential link explicit.

Ten of 11 researchers do give AI credit for at least some of the acceleration they observe (nine do so explicitly; I am inferring that C is doing the same, based on what I understand the interview questions to have been), variously mentioning that it makes running experiments cheaper (four), extends what a single person can do (two), and/or delivers step changes as models improve (four).

The magnitude of the acceleration, however, isn't clear from the published excerpts, and three of the 11 researchers cited seem to suggest that non-AI factors - with two naming hiring - are as or more important for the general speed up than AI.

### **Read excerpt by excerpt, researchers' accounts are more varied than the per-person classification scheme used in the report suggests.**

Each researcher with more than one reported excerpt gives answers that differ with respect to what, exactly, is accelerating, in what ways, and why.

For example, Researcher L says that it is "definitely the case that we're accelerated by claude," but also that their "attribution [mostly not to Claude] and uncertainty remain," and "Guesses 15-20% is due to AI." Claude, using METR's prompt, rated Researcher L "No" on whether they support >2x acceleration in their area of work from Claude. That seems broadly right to me, but also elides some of the nuance in their responses: yes, an acceleration is happening, yes, Claude is contributing modestly to that, but not enough to support >2x acceleration due to Claude.

It's also worth noting that whether Claude scored a researcher Yes may depend on whether the researcher mentioned a specific size or rate of acceleration (to be clear, this is my inference). A and B, for example, specifically mention multipliers. But beyond that, scoring choices are a bit opaque: C, D and E don't mention a multiplier, but are scored Leans yes. F, H, and J likewise don't mention a multiplier, but are scored Borderline or Unclear. And if you look at the published excerpts themselves, in detail, each researcher's responses are more nuanced than the overall score implies. A, for example, supports ">2 years of progress in 1 year," but also describes an "80% reduction in time between idea and experiment." To me, that seems to highlight two related but distinct accelerations: 1) overall progress and 2) idea/experiment pace.

The table below presents how my reanalysis lands with respect to the key interview-related report claims listed above, regrouped, plus METR's note that interviewees read the question differently.

| Claim | Does my reanalysis of published excerpts agree? | Why |
| --- | --- | --- |
| Interviews broadly support the claim that AI usage has accelerated the pace of capabilities progress (claims 1 and 4) | Qualified yes | Ten of 11 researchers give AI credit for at least some of the acceleration they observe. But only four speak directly to capabilities or research progress (A, E, J, L), while four describe an acceleration without saying what (D, F, G, K), and three others seem to be speaking specifically to work or experiments (B, C, H) - which may be capabilities related, but we can't confirm that from the available evidence. |
| Staff self-report dramatic uplift, though the evidence is sometimes hard to interpret (claim 2) | Yes | Two researchers specify multipliers (A ("greater than 2X speedup"), and B ("3X more productive" in general)). But the variation within each researcher's published excerpts makes uplift hard to systematically quantify. |
| Capabilities progress has accelerated by a factor of 2X or greater (claims 3 and 5) | Can't assess | Only two researchers in the published excerpts specify a multiplier (see row 2). The other estimates METR had access to aren't published. Support for AI as a driver is quite clear (row 1), but 2x or greater acceleration isn't, according to the published excerpts (row 2) - so magnitude can't really be assessed with the available excerpts. |
| Other: Interviewees read the question differently | Yes | All seven researchers for whom more than one excerpt is published give different answers across those excerpts - so there is variation across researchers, but also within each interviewee's published excerpts. |

## Implications

Stepping back, the published interview excerpts, seen as a whole, are limited in what they say about 1) what is accelerating, specifically, (is it researchers' work in general? Their ability to run experiments? or specifically capabilities progress?) 2) how large that acceleration is, and 3) how much of that acceleration is due to AI (as opposed to whether AI is contributing at all, on which researchers are fairly consistent).

There are two takeaways from METR's decision to score each interviewee once, against a single question that merges both credit for and magnitude of acceleration:

1. The analysis doesn't clearly convey how unanimous researchers are in assigning credit to AI (ten of 11 researchers credit AI with at least some of the acceleration, vs five scored as Yes or Leans yes in the report);
2. The published excerpts don't actually say much about capabilities progress specifically, or the overall pace of acceleration.

This isn't to say that the overall METR analysis is wrong, especially given how little public data there is. Instead, I'm drawing a narrow, but I think useful, lesson from this analysis: when analyzing interview data, do so against distinct questions, rather than bundling multiple questions together. The more granular approach I've used here suggests that, according to the published excerpts, interviewees concur that AI is among the factors driving acceleration, but offer much less support for how much it is doing so, or what, exactly, is being accelerated. For assessments like this, whose conclusions carry quite a bit of weight, I'd argue this kind of nuanced analysis approach should be the standard when interview evidence is used to support headline claims.

**Acknowledgments:** *Many thanks to two reviewers for their feedback on earlier drafts of this post, and to Claude for feedback, editing support, and creating the preview image. All arguments and any errors are mine. If I got anything wrong, let me know!*

## Methods Appendix

### Data

To conduct this reanalysis, I used the 28 interview excerpts (quotes and/or notes) from interviews with 11 researchers (listed A-L in the report, with I seemingly skipped) published in the public report. Because five of the excerpts made two distinct points, I split them, leaving me with a total of 33 segments to analyze.

### Coding

I read each segment as speaking to whether and/or how the interviewee assessed overall acceleration in the researcher's area of work, and if any noted acceleration was attributable to use of AI. This meant, in a few cases, I inferred what researchers meant.

I assigned each segment one code per question, using the scheme laid out in the table below.

| Question | Codes |  |  |  |
| --- | --- | --- | --- | --- |
| 1. Is acceleration claimed? | Yes | Limits or doubts | No claim |  |
| 2. What is accelerating? | Capabilities or research progress | Work or tasks | Experiments or ideas | n/a |
| 3. Who or what gets the credit? | AI | Another factor | Both, unranked | Not stated |

Claude initially coded each segment, after which I reviewed, revised, and finalized, based on my own reading of the evidence.

### Analysis

Then, again using my guidance, Claude drafted themes from the coded segments, such that we had one set of themes for each of the questions listed in the table above, plus another set of emergent themes about variation within researchers. After reviewing and editing the themes, I then affinity mapped them to draw out crosscutting patterns, and developed the findings covered in the post above. Note that all counts mentioned refer to researchers, NOT segments.

1. **[^](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d#fnrefi0w93yvnewf)**

   It's important to distinguish between 1) the published excerpts, 2) the full set of interviews, and 3) the full set of data, from various sources, METR used to inform its assessment. **This post touches only on item #1**, not #s 2 or 3.
2. **[^](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d#fnrefyvlgrorvji)**

   To be very clear, METR is transparent about the limits of the interview evidence, noting that [interviews vary in length and depth](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=Interviews%20vary%20in%20length%20and%20depth), interviewees interpreted the question differently (personal vs org-wide speedup, for example), and [some interviews and documents discuss cumulative rather than instantaneous acceleration](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=Some%20interviews%20and%20documents%20are%20implicitly%20or%20explicitly%20discussing%20cumulative%20acceleration). As I've noted elsewhere, the published interview excerpts are not the primary data source for the report's conclusion (they are one of [three important unredacted sources](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=We%20highlight%20three%20important%20unredacted%20sources) METR highlights on AI's contribution to that acceleration); the estimate about the size of the acceleration rests on the AECI data and [redacted evidence](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#:~:text=we%20also%20saw%20redacted%20evidence%20that%20significantly%20informed%20our%20view).
3. **[^](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d#fnrefp97ul9grvpi)**

   You could argue that, if all the researchers interviewed are working specifically on capabilities, then any acceleration they mention with respect to their own work would therefore be about capabilities progress. I think that's a reasonable inference! I also think - based on the information available in the public report - it's one we can't draw with complete certainty. And the broader lessons of this post, about a more nuanced analysis approach, hold even if we do assume all researchers were referring to capabilities specifically.

  
  
[Discuss](https://www.lesswrong.com/posts/PdYyKPFYsZ3QJNnRm/a-closer-look-at-the-interview-evidence-in-metr-s-ai-r-and-d#comments)
