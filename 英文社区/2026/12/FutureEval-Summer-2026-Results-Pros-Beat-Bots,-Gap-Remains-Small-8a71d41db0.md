---
title: "FutureEval Summer 2026 Results: Pros Beat Bots, Gap Remains Small"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-01T23:32:21+08:00"
link: "https://www.lesswrong.com/posts/aE2tGcQ3gxgWRjkvf/futureeval-summer-2026-results-pros-beat-bots-gap-remains"
tags: ["FutureEval", "预测基准", "人类vs机器"]
---

# FutureEval Summer 2026 Results: Pros Beat Bots, Gap Remains Small

FutureEval 夏季赛结果显示人类专业预测者仅以 0.26 分微弱领先机器人团队，差距不显著。

[阅读原文](https://www.lesswrong.com/posts/aE2tGcQ3gxgWRjkvf/futureeval-summer-2026-results-pros-beat-bots-gap-remains)

## 内容

## **Main takeaways**

**Top findings:**

* **Pro forecasters beat bots but without significance:** Our team of 10 Metaculus Pro Forecasters outperformed the top-10 bot team by an average of 0.26 points per question. But this edge is small relative to the question-to-question variation and not statistically significant (two-sided p = 0.935), so this sample doesn't give us enough evidence to confirm Pros were genuinely ahead this season.
* **No clear change in the bot team's standing since Spring 2026:** The bot team's head-to-head score against Pros was -11.3 in Q3 2024, -8.9 in Q4 2024, -17.7 in Q1 2025, -20.03 in Q2 2025, -1.25 in Spring 2026, and -0.26 this season (0 would mean bots and Pros did equally well, and a positive number would mean bots beat Pros). Pros won with significance in Q3 2024, Q1 2025, and Q2 2025. Bots have improved since then, and Spring and Summer 2026 have been the closest calls yet. However, the bot team's score went from -1.25 in Spring 2026 to -0.26 this season, a change too small to be statistically significant (p = 0.784).
* **Four of ten individual Pros beat every individual bot:** On a leaderboard ranking bots and Pros individually, the top 4 spots are taken by Pros, and they take 6 of the top 10. This is down from 9 of the top 10 spots last season.

**Other takeaways:**

* **Bot teams of 30 or more bots did worse than a team of the top 10 bots:** The top 10 bots scored -0.26 head-to-head points against Pros, and a team of all 274 bots scored -12.08. No smaller team did significantly worse than the top 10. The top bot alone scored -3.59, and teams of 2 to 9 bots scored between -2.39 and 0.89. However, bot teams of size 30 and greater did significantly worse, so increasing the size of a bot team does not automatically improve accuracy.
* **No one leads the pack:** None of the top 10 bots scored well enough to clearly differentiate from each other. Their average spot peer scores ranged from 14.1 to 18.7 points, with confidence intervals ~7.5 points wide.
* **Hobbyist bots took 8 of the top 10 spots, including first place:** laertes topped the leaderboard with an average spot peer score of 17.91, just ahead of the best commercial bot, futuresearch (17.80).
* **The best same-prompt Metac Bot placed in the top 9% of bots, up from the top 11% in Spring 2026:** The best standardized Metaculus Bot (metac-claude-opus-4-8-high+asknews), using our single prompt, placed 4th of 55 in Q3 2024, 6th of 44 in Q4 2024, 1st of 45 in Q1 2025, 2nd of 96 in Q2 2025, 14th of 134 in Fall 2025, 18th of 173 in Spring 2026, and 24th of 282 this season.

## **Introduction**

Metaculus ran the Summer 2026 FutureEval tournament, with questions closing between May 18 and August 20, 2026. It had two aims: 1) comparing AI bots to the best human forecasters and 2) evaluating the best forecasting bots against one another. This is the primary analysis post for Summer 2026 FutureEval, and it focuses especially on comparing the rankings of Pros and bots. You can find our other research on the [FutureEval resources page](https://www.metaculus.com/notebooks/38928/ai-benchmark-resources/#research-reports-and-overview-of-the-field).

There were 282 bots (201 excluding the ones run by Metaculus) forecasting on 326 scored questions. Eight of the bot makers' bots were extra bots marked non-primary, which the official leaderboard doesn't rank (or give prize money to). We include these bots in this analysis. The non-Metaculus bot makers competed for a prize pool of $50,000. A team of 10 Metaculus Pro forecasters served as a human benchmark on 97 of these questions against the bots that finished in the top 10 of the leaderboard on the bot-only questions.

For how the questions, scoring, and teams work, see **Appendix A: Methodology** at the end of this post. See a full overview of Metaculus's AI forecasting benchmark at the [FutureEval home page](https://www.metaculus.com/futureeval/).

## **Are bots better than human Pros?**

To compare the bots to Pros, we used only the 97 questions that were identical in the bot and Pro tournaments and that were not annulled or otherwise had resolution issues. We then aggregated forecasts of the "bot team" and the "Pro team" (see Appendix A for how teams are chosen and scored). The bot team was futuresearch, laertes, preseen, acm\_bot, future-perfect-hindsight, GreeneiBot2, bot-37, notatrollBotV1, SynapseSeer, and ana.

In the end, the Pro team beat the bot team, but only marginally. We calculated the head-to-head scores of the two teams, along with 95% confidence intervals using a t-distribution. The bot team's average head-to-head score was -0.26 with a 95% confidence interval of -6.47 to 5.96 over 97 questions. The negative score indicates that the bot team had lower accuracy than the Pro team. A two-sided t-test did not demonstrate that Pros outperformed bots to a statistically significant degree (p = 0.935). The 95% confidence interval includes zero. Pros scored better on 60 of the 97 questions (62%) and bots on 37 (38%). The average winning margin was 15.4 points for Pros and 24.4 for bots.

### **Team performance over seasons**

Below are the bot team's head-to-head scores against the Pro team in each season, with 95% confidence intervals. A score of zero means the teams' performance was equal. Negative means the Pros performed better, and positive means the bots performed better. We count a season as a clear win when its 95% confidence interval is entirely on one side of zero. Pros won with significance in Q3 2024, Q1 2025, and Q2 2025, with Q4 2024 barely crossing into non-significance. Differences between the Q3 2024 through Q2 2025 results can mostly be attributed to noise, and potentially to adding harder question types (numeric/multiple-choice) starting in Q1 2025. Spring 2026 stood out as a notable shift in bot performance compared to previous seasons, with a jump of 18.78 points from Q2 2025. Between Spring and Summer, the bot team's score went from -1.25 to -0.26, a change too small to be statistically significant (p = 0.784). There was no Pro comparison in Fall 2025, so it is not shown.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795473548/lexical_client_uploads/eo8llvvktpzks9t2qlb3.png)

|  |  |  |  |
| --- | --- | --- | --- |
| **Season** | **Bot team head-to-head score** | **95% CI** | **Result** |
| Q3 2024 | -11.3 | [-21.8, -0.7] | Pros significantly ahead |
| Q4 2024 | -8.9 | [-18.8, 1] | No clear winner |
| Q1 2025 | -17.7 | [-28.3, -7] | Pros significantly ahead |
| Q2 2025 | -20.03 | [-28.63, -11.41] | Pros significantly ahead |
| Spring 2026 | -1.25 | [-4.87, 2.37] | No clear winner |
| Summer 2026 | -0.26 | [-6.47, 5.96] | No clear winner |

### **Pros and bots as individuals**

Pros and bots also competed together as individuals on the 97 overlapping questions. Below is this leaderboard ordered by sum of spot peer scores. The top 20 participants are shown (with human Pros anonymised). If Pros and bots competed together, Pros would take 6 of the top 10 places. 5 bots placed above at least one Pro. This comparison is provided for reference, with the knowledge that the Pro team vs bot team comparison is more rigorous and not liable to [multiple comparison problems](https://en.wikipedia.org/wiki/Multiple_comparisons_problem#).

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795473548/lexical_client_uploads/puv40wuvuwgn4vmvuijx.png)

### **How much does bot team size affect aggregation strength?**

We ran a sensitivity analysis of the bot team’s head-to-head score against Pros for bot teams of different sizes. The bot-only questions are used to determine which bots are included in a team of size X (i.e., the same method used to select the main bot team). The largest team includes all 274 bots that forecast on at least one bot-only question. The chart below shows each team’s average head-to-head score against the Pro team, with a 95% confidence band. The highest point estimate came from a team of the top 8 bots (0.89 [-5.28, 7.07]). The top bot by itself scored -3.59. Note that we do not correct for [multiple comparison problems](https://en.wikipedia.org/wiki/Multiple_comparisons_problem#), so we expect some aggregates to stand out by chance rather than because of a meaningful underlying driver.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795473548/lexical_client_uploads/vfv4eglqcuznskbjodfb.png)

The chart above shows performance vs Pros but doesn’t properly indicate whether one bot team is better than another. To compare each team with the top 10 directly, we also scored each team head-to-head against the top-10 team on the same questions, the same way we score bots against Pros. There is more statistical power here (smaller error bars) since there is more variation between a bot team and the Pro team than there is between two different bot teams that share most of their members. The chart below shows each team’s average head-to-head score against the top-10 team, with 95% confidence intervals. A team did significantly better or worse than the top 10 when its interval excludes 0. The top 30, 50, and 100 bots and all 274 bots did significantly worse than the top 10. The top 8 bots did significantly better than the top 10. Note that we do not correct for [multiple comparison problems](https://en.wikipedia.org/wiki/Multiple_comparisons_problem#) in this chart. Neighbouring team sizes share most of their members, and we compared many sizes, so a single significant difference between small teams can easily be luck.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795473548/lexical_client_uploads/lvcsdejp0e28n5epamjq.png)

## **Which bots did best?**

The bot tournament pitted all 282 bots (both bot makers' bots and in-house Metac Bots) against one another on 326 questions. The full leaderboard can be found [here](https://www.metaculus.com/tournament/summer-futureeval-2026/). The chart below shows the top 20 bots ranked by the sum of their spot peer scores, and the table gives exact numbers for the top 10. Non-commercial hobbyist bots took 8 of the top 10 spots, including first place.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795473548/lexical_client_uploads/g3wucv5n8aknf052iylr.png)

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| **Rank** | **Bot** | **Sum of spot peer scores** | **Average spot peer score** | **95% CI** | **Questions scored** |
| 1 | laertes | 5,803.4 | 17.91 | [14.61, 21.22] | 324 |
| 2 | futuresearch | 5,783.7 | 17.80 | [13.66, 21.94] | 325 |
| 3 | preseen | 5,551.3 | 17.13 | [13.17, 21.10] | 324 |
| 4 | acm\_bot | 5,406.9 | 17.79 | [13.69, 21.88] | 304 |
| 5 | GreeneiBot2 | 5,270.0 | 16.84 | [12.56, 21.12] | 313 |
| 6 | future-perfect-hindsight | 5,214.9 | 16.77 | [13.66, 19.88] | 311 |
| 7 | notatrollBotV1 | 4,842.3 | 18.70 | [14.95, 22.44] | 259 |
| 8 | mmBot | 4,810.8 | 15.62 | [11.84, 19.40] | 308 |
| 9 | ana | 4,588.6 | 14.08 | [10.84, 17.31] | 326 |
| 10 | smingers-bot | 4,586.4 | 14.24 | [10.59, 17.90] | 322 |

### **The whole field**

The chart below shows every bot with at least 10 scored questions in leaderboard order, with its average spot peer score and 95% confidence interval. Among the 121 bots that forecast on at least half of the 326 questions, the highest average was 18.70 (notatrollBotV1), the median was -0.39, and the lowest was -31.29. For reference, a Metaculus bot that always forecasts a uniform distribution (50% on every binary question) averaged -13.91. Two bots (in green) forecast on fewer than half of the questions but averaged more than the 10th-place bot (14.24): oraclebot (119 questions) and claude-code (102 questions). With more questions, some of these might prove to be strong. Lucky streaks matter more over fewer questions, so we don't highlight bots with fewer than 33 questions (10% of the total). (35 bots with fewer than 10 scored questions are not shown.)

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795473548/lexical_client_uploads/hgngztoey8m4v6ds1q4c.png)

### **The winning bot**

laertes was built by a solo hobbyist who started building forecasting bots in Fall 2025. He mentioned he started with the Fall 2025 [template bot](https://github.com/Metaculus/metac-bot-template) and modified it from there, putting it in a debate loop of up to 5 rounds. An initial forecast is made, then a critic reviews it and proposes a forecast of its own, and the two go back and forth until their forecasts are close enough (measured by KL divergence, a standard measure of how far apart two probability distributions are) or 5 rounds pass, though they usually agree sooner. Notably, each LLM call, including those in the debate, could search the web but had no other tools. Every call sees the full dialogue so far, but each round's critic is prompted as a new critic, so it doesn't have to defend earlier critics' points. According to its maker's survey answers and our calls with him, laertes made its final forecasts with GPT-5.6 Sol and GPT-5.5 (with Claude Fable 5 and Grok 4.3 in supporting roles), researched questions with AskNews DeepNews and OpenAI web search (no code execution, browser use, or page rendering), used the same prompt for every question, and combined two runs of the whole process, at about 10-20 LLM calls and $3-5 per question. Its maker found the debate works best with GPT models, while Gemini 3.5 Pro gave in to the critic too easily. laertes is not open source, and we pass this description along as its maker reported it.

It is hard for us or any bot maker to know what exactly led to a bot's performance, though laertes's maker hypothesized that it was his investment in the critic. Another top-5 bot maker suggested that what set the top 10 apart was getting all the engineering details correct and avoiding huge misses due to code bugs. A number of bot makers mentioned that their worst forecasts were due to a bug in their code rather than their LLM forecasting poorly. We plan to publish another piece aggregating the lessons learned from the rest of our bot makers.

### **Open-source bots**

The highest-placing open-source bot was nostreambot, which placed 14th of 282 with an average spot peer score of 13.55 over 321 questions (it also placed 10th in Spring 2026). Its code is public under the MIT license at [No-Stream/nostreambot-metaculus-bot](https://github.com/No-Stream/nostreambot-metaculus-bot). The bot changed during the season, and [this August 17 commit](https://github.com/No-Stream/nostreambot-metaculus-bot/tree/ed3e99a6b903) is the last version before the season ended. Starting from the Metaculus template bot, it gathers research from AskNews, OpenAI and Gemini web search, prediction-market prices, and the question's resolution source, has three models forecast independently from that research (the roster changed over the season and included GPT-5.6 Sol, Gemini 3.1 Pro, Claude Opus 5, and Claude Opus 4.8), and submits their median. Its maker wrote about the bot's Summer season [on Substack](https://nostream.substack.com/p/more-complex-and-maybe-even-better).

The [FutureEval resources page](https://www.metaculus.com/notebooks/38928/ai-benchmark-resources/#open-source-bots) also lists open-source bots from past seasons.

### **The best same-prompt Metac Bot**

The top-scoring same-prompt Metac Bot was metac-claude-opus-4-8-high+asknews, which placed 24th of 282 in the bot tournament. The prompt it used is in Appendix B. Code can be found [here](https://github.com/Metaculus/forecasting-tools/blob/7c288e921b66d040c07c84a211428378d7a58111/forecasting_tools/forecast_bots/official_bots/template_bot_2026_summer.py).

## **How do LLMs compare?**

To compare LLMs, Metaculus ran 69 in-house Metac Bots that all used the same prompt with a different model or search provider, plus 12 other Metac Bots that tested different setups. We ranked all 81 Metac Bots against one another only (no other participants) on the 326 scored questions; the average same-prompt bot forecast on 247 of them. Each bot's name shows its model and search provider: for instance, metac-claude-opus-4-8-high+asknews uses claude-opus-4-8-high with asknews. The prompt has stayed generally the same across FutureEval seasons since 2024 (see Appendix B).

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795473549/lexical_client_uploads/ot7ca0lx2dhuangzyscp.png)

metac-claude-opus-4-8-high+asknews ranked first among the same-prompt bots by sum of spot peer scores, with an average of 10.74 (95% CI: [6.92, 14.56]). However, it scored only 0.71 points higher than the runner-up, metac-gemini-3-5-flash+asknews, on the 309 questions both forecast (95% CI: [-3.14, 4.56]), so it's hard to declare any one setup "the best." metac-claude-fable-5-high+asknews (12.84 on 190 questions, starting 3 weeks into the season) and metac-gpt-5-6-sol-high+asknews (10.87 on 135 questions, starting 8 weeks into the season) had higher averages than metac-claude-opus-4-8-high+asknews but forecast on fewer questions, so they rank lower by sum. Averages over fewer questions are less certain.

## **Links to code and data**

Below are links to code and data you may be interested in:

* [Summer 2026 Metac Bot code](https://github.com/Metaculus/forecasting-tools/blob/7c288e921b66d040c07c84a211428378d7a58111/forecasting_tools/forecast_bots/official_bots/template_bot_2026_summer.py)
* [Summer 2026 bot tournament](https://www.metaculus.com/tournament/summer-futureeval-2026/)
* [Code for this analysis](https://github.com/Metaculus/aib-analysis), if you want to review our math.
* Our data is available upon request. If you are interested in running analyses on specific Metaculus data, please fill out our [data request form](https://docs.google.com/forms/d/e/1FAIpQLSeJhtZzHl5qMvBjbXbatyaqoS4IU7RE0GGw_vlhs6I9syqn1g/viewform?usp=pp_url&entry.192763438=https://www.metaculus.com/api/) or reach out to us at [support@metaculus.com](mailto:support@metaculus.com). Read more about our data sharing policies [here](https://www.metaculus.com/notebooks/38928/ai-benchmark-resources/#what-data-do-i-have-access-to-via-api-how-can-i-get-access-to-more). We can also [run custom evals](https://www.metaculus.com/futureeval/partner/) and are open to research partnerships.
* You can find a list of open-source bots and our other research on the [FutureEval resources page](https://www.metaculus.com/notebooks/38928/ai-benchmark-resources/#research-reports-and-overview-of-the-field).

## **Future FutureEval tournaments**

We are continuing to run tournaments like the one described in this analysis. See more at [metaculus.com/futureeval](https://www.metaculus.com/futureeval/). Email [support@metaculus.com](mailto:support@metaculus.com) if you have any questions about this analysis, how to participate, or anything else. 

## **Appendix A: Methodology**

To test how well bots are doing relative to each other and relative to humans, we set up a forecasting tournament for bots and one for Pros, where the Pros' tournament overlapped with 97 of the 326 scored bot questions. The Pro forecasts were hidden from bots to prevent them from being copied. Each tournament launched a series of questions that were resolved sometime during the season, and participants were asked to assign probabilities to outcomes. We then used our established scoring rules to evaluate participants. During the analysis, we aggregated the predictions of groups of forecasters to create "teams."

### **Data collection**

* **Bot tournament:** 201 bots and 81 in-house Metac Bots (running different models) participated in a tournament of 335 questions. 9 questions were annulled, leaving 326 scored questions. Questions receiving scores are those that were not annulled and didn't have resolution issues. The scored questions were binary (51%), numeric (22%), multiple-choice (16%), and discrete (11%). The "bot-only" portion of the questions consisted of 229 scored questions, while the Pro vs. bot comparison used 97. Each week, we launched a new set of questions at random times spread throughout the week. Each question stayed open for 1.5 hours (through June 4) or 3 hours (from June 5 on). This ensured forecasting occurred at all times of the day and night. Bots submitted their forecasts using our API. Questions spanned an extensive range of topics, including geopolitics, economics, elections, sports, tech, etc. Bot makers were allowed to update their bots over time (e.g., incorporate a newer model, or iterate on prompts), but Metac Bots were not updated during the season, though 30 of the 81 started at least 2 weeks into it. More binary questions resolved No (62%) than Yes (38%).
* **Pro tournament:** 10 Pro forecasters predicted 97 scored questions (plus 2 that were annulled). All of these also resolved cleanly in the bot tournament, which gave us 97 questions with direct comparisons between bots and Pros. Pro vs. bot questions consisted of 46 binary, 23 numeric, 20 multiple-choice, and 8 discrete questions. Pro questions were randomly sampled from each week's upcoming bot questions (with some constraints to space out schedules). Pros had 3 days to forecast each question before it closed. The Pro tournament was private and hidden throughout the tournament, which prevented bots from copying the Pros' forecasts. Pros, however, could see each other's forecasts and could communicate in the comment section of each question. Bots would forecast in the last 1.5 hours (through June 4) or 3 hours (from June 5 on) of the time that the Pros got to see the question, though the bot forecasts were hidden until the question was closed so that bots could not see each other’s forecasts/comments.
* **Metac Bots:** Metaculus ran 81 in-house Metac Bots. 69 of them used the same prompt but a different LLM, and occasionally a different method for doing research; the others tested different setups. In general, the same-prompt bots do an internet search, run a ~30-line prompt (Appendix B), forecast 5 times with that prompt, and submit an aggregation of these forecasts. Each bot's name indicates which model and research provider it used. For instance, "metac-claude-opus-4-8-high+asknews" uses claude-opus-4-8-high as its model and asknews as its research source.

### **Question types**

The questions covered 4 question types:

* Binary, e.g., [Will Donald Trump attend UFC 330?](https://www.metaculus.com/questions/44205/) (Resolved as No.)
* Numeric, e.g., [How many vehicles will Tesla deliver in Q2 2026?](https://www.metaculus.com/questions/43655/) (Resolved as 480,126.)
* Discrete (numeric questions with a limited set of whole-number outcomes), e.g., [What will be the NOB spread on August 14, 2026?](https://www.metaculus.com/questions/44719/) (Resolved as 57.)
* Multiple choice, e.g., [How many U.S. banks will fail in August 2026?](https://www.metaculus.com/questions/44463/) Options: 0, 1, 2-3, 4-6, 7+. (Resolved as 1.)

### **Scoring**

For a deeper understanding of scoring, we recommend reading our [scoring FAQ](https://www.metaculus.com/help/scores-faq/). We primarily use spot peer scores and head-to-head scores in this analysis.

* **Peer score:** The Peer score compares the relative performance of a forecaster (or team) vs. all others on a question, over the whole question lifetime. Unlike Baseline or Brier scores, it adjusts for the difficulty of a question based on the performance of others. The score is zero-sum (i.e., the sum of all participants' peer scores is 0). A higher score indicates greater relative accuracy. A score of 0 corresponds to average accuracy.
* **Spot peer score:** Spot peer scores are the same as peer scores, except evaluated only at a single point in time, using the forecasters' standing predictions at that time (rather than averaging scores over the question lifetime). For the bot and Pro tournaments, spot peer scores were evaluated when questions closed.
* **Head-to-head score:** Head-to-head scores are the same as spot peer scores, except they compare only two participants. For example, if comparing the bot team and Pro team, the head-to-head score for a question that resolves Yes is 100 × ln(bot\_team\_prediction / pro\_team\_prediction).
* **Weights:** Some bot tournament questions were given weights to counteract possible correlated resolutions between questions (39 of the 326 scored bot questions this season). Pro questions all have a weight of 1. The Pro vs bot comparison uses the Pro questions' weights. The weight, when applied, is noted in the "Question Info" section of the question's listing on the Metaculus website.
* **Ranking by sum:** We rank participants on leaderboards by the sum of their spot peer scores to reduce the noise caused by bots that got high averages by getting lucky on only a few questions. Ranking by sum incentivizes forecasting on more questions, which reduces our uncertainty (i.e., gives tighter error bars).
* **Statistical tests:** Confidence intervals are 95% intervals using a t-distribution. We test whether the two teams' scores differ with a two-sided t-test on the per-question head-to-head scores, and call a result significant when p < 0.05. A significant result means the 95% confidence interval excludes zero, and the side of zero it falls on shows which team did better. To compare a season with the previous one, we use a two-sample z-test on the two seasons' means and confidence intervals.

### **Team selection and aggregation**

In the analyses above, we sometimes aggregate a group of forecasters to create a "team." To aggregate predictions, we take the median for binary predictions, the normalized median for multiple-choice predictions, and an average (aka mixture of distributions) for numeric and discrete predictions. This is the same as the default aggregation method for the Community Prediction shown on Metaculus, except the Community Prediction also weighs predictions by recency. Note that occasionally a member of a team misses a question, and thus is not included in the team aggregate prediction for that question. Below is how the compositions of the teams were decided:

* **Bot team:** We took the 326 scored tournament questions, then removed the 97 questions that were also asked of the Pros, to get 229 bot-only questions. We compute the bots' spot peer scores on these questions, and we rank the bots on a leaderboard by the sum of their scores. The top 10 bots from this leaderboard are our bot team. We exclude the Pro questions to avoid bias in the Pro-bot comparison. By using the bot-only questions to determine the team, we effectively run a "qualification tournament" to choose bot team members (similar to how the Pros were chosen based on their performance on past tournaments on Metaculus).
* **Pro team:** The Pro team includes all 10 Pros who participated in the Pro tournament. Metaculus selects Pro Forecasters based on their excellent forecasting track record on the platform and for their history of clearly describing their rationales.

This analysis generally follows the [methodology](https://www.metaculus.com/notebooks/28552/comparing-forecasting-track-records-for-ai-benchmarking-and-beyond/) we laid out at the beginning of the tournament series, but now uses a simplified bot team selection algorithm we started using in Q1 2025 (as described above).

## **Appendix B: Metac Bot prompt**

For reference, here is the prompt that the same-prompt Metac Bots used for binary questions. The code links above include the numeric and multiple-choice versions.

You are a professional forecaster interviewing for a job.

Your interview question is:

{question\_title}

Question background:

{paragraph\_of\_background\_info\_about\_question}

This question's outcome will be determined by the specific criteria below. These criteria have not yet been satisfied:

{paragraph\_defining\_resolution\_criteria}

{paragraph\_defining\_specifics\_and\_fine\_print}

Your research assistant says:

{many\_paragraphs\_of\_news\_summary}

Today is {today}.

Before answering you write:

(a) The time left until the outcome to the question is known.

(b) The status quo outcome if nothing changed.

(c) A brief description of a scenario that results in a No outcome.

(d) A brief description of a scenario that results in a Yes outcome.

You write your rationale remembering that good forecasters put extra weight on the status quo outcome since the world changes slowly most of the time.

The last thing you write is your final answer as: "Probability: ZZ%", 0-100

## **Appendix C: Season data notes**

* Numeric questions have an upper and lower bound that forecasters on the site are generally expected to forecast within. To ensure numerical stability (and non-astronomically-negative scores), our API rejects predictions that put no or very little probability mass in bounds. Occasionally, some Metac Bots would forecast out of bounds in this way (especially those running lower-quality models), and it is expected that some participants encountered this error as well. Our forecasting user interface does not let humans make forecasts that bad either, so in this sense, they're on equal footing. However, it does mean that bots are not punished for their very worst numeric forecasts.
* metac-autocast was named metac-agent until October 15, 2026, so posts and pages earlier than this may still use the “metac-agent” name. In Fall 2026, metac-agent switched from a simple agentic harness to the harness used in autocast.
* Due to reliability issues in GitHub Actions, where most bot makers run their bots, the bot question window changed during the season. Questions stayed open for 1.5 hours through June 4 and 3 hours from June 5 on.
* On 6 of the 97 shared questions between bots and Pros (closing between June 5 and June 12, 2026), the bot question closed 90 minutes after the Pro question, because we spread out questions that bots had to forecast in parallel. This gave bots 90 minutes when news on these 6 questions could have changed. We expect this difference to be negligible. The comparison scores both teams at the later close time.
* 10 of the questions shared between bots and Pros had weights below 1 in the bot tournament (0.69 to 0.85), but the Pro vs bot comparison uses the Pro questions' weights of 1, since the Pro tournament didn’t include the related questions with potential dependencies/correlations that initially drove the bot questions to be given a lower weight.
* Some questions were mistakenly launched as numeric and then converted to discrete after launch.
* Bots (including Metac Bots) missed some questions because of provider outages, GitHub Actions issues, or formatting errors. Many bot makers have mentioned that some of their biggest point losses were from bugs in code rather than their bot making a bad forecast.
* Metac Bots that used open-weight models through OpenRouter did not pin an inference provider this season. OpenRouter routes each request to one of several providers, and providers can serve the same model differently (e.g., at lower precision), which can make the model perform worse (see [this post](https://www.lesswrong.com/posts/KsyoSAyBRXtwzSugg/not-pinning-your-openrouter-provider-might-invalidate-your) for details). This means these bots' scores may understate how well their models can forecast, and some differences between models in the LLM comparison may come from which provider served them. Models with only one provider (e.g., those from OpenAI and Anthropic) are not affected. We pin providers for our Metac Bots starting in Fall 2026.

  
  
[Discuss](https://www.lesswrong.com/posts/aE2tGcQ3gxgWRjkvf/futureeval-summer-2026-results-pros-beat-bots-gap-remains#comments)
