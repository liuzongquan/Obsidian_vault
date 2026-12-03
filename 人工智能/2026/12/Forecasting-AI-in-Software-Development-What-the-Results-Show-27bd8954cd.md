---
title: "Forecasting AI in Software Development: What the Results Show"
source: "The JetBrains Blog"
category: "人工智能"
score: 72
published: "2026-12-03T18:27:20+08:00"
link: "https://blog.jetbrains.com/research/2026/12/forecasting-ai-swe/"
tags: ["JetBrains", "Metaculus", "AI预测"]
---

# Forecasting AI in Software Development: What the Results Show

JetBrains 公布 AI 软件开发预测挑战结果，对比 6039 条预测与开发者生态调查中开发者对委托 AI 编码的意愿。

[阅读原文](https://blog.jetbrains.com/research/2026/12/forecasting-ai-swe/)

## 内容

When we talk about the future of AI in software development, we often ask what models will be able to do next. But what will developers be willing to let them do? Being able to complete a task does not necessarily mean developers are ready to hand it over.

We explored both questions in [AI Outlook With JetBrains](https://www.metaculus.com/tournament/jetbrains/), our forecasting challenge on Metaculus. Thank you to everyone who contributed forecasts and completed the research questionnaire. Congratulations to our top three forecasters: **tdeeno**, who finished first with 529 points; **dimaklenchin**, second with 525; and **KirillYakunin**, third with 515! See the [full tournament leaderboard](https://www.metaculus.com/tournament/jetbrains/) for all rankings and prize allocations. *If a prize is listed next to your account, please contact Metaculus at support@metaculus.com about claiming it.*

Across 6,039 forecast submissions from 296 participants, people predicted AI benchmark results and developers’ attitudes toward AI. Comparing those predictions with the results showed where forecasters understood the developer community and where developers surprised them. For the developer community attitudes, we used JetBrains’ recent edition of the [2026 Developer Ecosystem Survey](https://devecosystem.jetbrains.com/).

We also wanted to understand what affects forecasting and how personal attitudes related to the accuracy of looking into the future. In a smaller subset of forecasters, we found an interesting pattern: people who expected working with AI to be more interesting and enjoyable tended to predict less willingness among other developers to delegate coding tasks. This is an exploratory finding, but it raises a question: how do we separate our own enthusiasm for AI from our expectations about other developers?

![forecasting AI results](https://blog.jetbrains.com/wp-content/uploads/2026/12/image1.png)

*Open circles show the median, or middle, of participants’ final forecasts. Filled circles show the official result of the prediction, the latest outcome of benchmarks or the data from 2026 Developer Ecosystem Survey that were used to resolve the challenge questions. A note: the workforce questions (lowering demand for developers or their replacement) measure beliefs about jobs, not observed job losses.*

## **Where developers surprised the forecasters**

For one, the developers’ readiness to delegate varied by task. While forecasters predicted that 44% of developers will be ready to delegate refactoring to AI; the survey result was 60%. For debugging, the corresponding figures were 34% and 46%. Other results went in the opposite direction. Forecasters expected about 69% of developers to be ready to use cloud-based generative AI at work; the result was lower, at 62%. They expected about 44% to believe in the lower demand of the software developers, while the actual community beliefs were lower (37%). There were also two near-exact calls: writing boilerplate code, at about 80% forecast versus 80% observed, and checking code for potential issues, at 63% versus 62%.

A general prediction that developers will embrace AI can therefore hide important differences. Willingness to delegate debugging, readiness to use a cloud service, and confidence about employment are separate questions, revealing the nuances beyond the more general question.

A [recent JetBrains report on developer sentiment](https://blog.jetbrains.com/research/2026/10/dynamics-of-sentiment-and-attitudes-toward-ai-among-developers/) puts these results in context. Readiness to delegate writing application logic rose from 18% in the period from April to June 2025, to 50% about a year later, from May to July 2026. For test writing, it rose from 50% to 75% in the same timeframe.

Growing acceptance coexists with concern about jobs. The same report found that 79% expected employers to require proficiency with AI development tools, up from 59% in 2024. In that sentiment report, the share believing AI coding would reduce demand for developers rose from 28% in 2024 to 37% in 2026. It is important to remember that these figures describe expectations, not measured job losses; they come from population surveys, rather than tracking the same people over time. Note that collection of the 2026 data also extended beyond our forecasting deadline, so these trends provide context rather than an explanation of individual forecasting errors.

## **An unexpected pattern among AI enthusiasts**

We could reliably connect 60 complete research questionnaires to participants’ forecasts. The questionnaire asked respondents how strongly interest, enjoyment, and fun would motivate them to start using AI at work. We combined these three answers into an interest/enjoyment score and examined how it related to their forecasts.

![forecasting AI](https://blog.jetbrains.com/wp-content/uploads/2026/12/figure_2.png)

*Each task includes respondents with a complete questionnaire and a forecast for that task, giving samples of 45–48 people. Dots to the left of zero mean that greater interest in AI went with lower forecasts of other developers’ willingness to delegate. Lines show 95% uncertainty intervals for each task; n is the number of respondents. Filled dots meet the conventional statistical threshold before adjusting for the many comparisons (raw p < .05).*

The overall result? All six estimated correlations were negative, but their strength varied. The clearest associations were for refactoring, improving or optimizing code, and debugging; checking code for potential issues showed little association.

## **Personal value told a different story about jobs**

People who expected to enjoy using AI tended to think fewer developers would be ready to hand coding tasks over to it. This pattern covered refactoring, improving code, checking for problems, understanding changes, writing boilerplate code, and debugging. The difference was modest. A one-point higher enjoyment score on the five-point survey scale went with forecasts about 1.5 percentage points lower (for example, 48.5% instead of 50%). These comparisons account for differences in participants’ answers on the other four survey measures.

![](https://blog.jetbrains.com/wp-content/uploads/2026/12/image2-1.png)

*Dots show how forecasts differed with a one-point higher score on each five-point survey scale. Lines show uncertainty around the estimates: longer lines mean less certainty. They represent 95% Bayesian credible intervals. Each comparison accounts for the other survey measures. The right panel concerns predictions about developers’ beliefs about jobs. The delegation panel uses 278 forecasts from 48 respondents; the workforce-beliefs panel uses 104 forecasts from 53 respondents. These models include available forecasts, so respondents did not need to forecast every question.*

The workforce questions asked forecasters to estimate what percentage of developers would agree that AI could eventually replace human developers or reduce demand for their work. Interest/enjoyment and personal value were associated with different expectations. Forecasters who expected to enjoy using AI predicted less widespread agreement with these statements. Those who expected AI to be useful to them predicted more widespread agreement. For example, an enjoyment rating of 4 out of 5, compared with 3 out of 5, corresponded to an estimated agreement rate about 1.9 percentage points lower. The same difference in usefulness ratings corresponded to an estimate about 1.9 points higher. These comparisons account for participants’ ratings on the other survey measures, allowing enjoyment and usefulness to be considered separately.

This suggests that enjoying AI and seeing personal benefits in it are worth asking about separately. Someone can look forward to using AI while also expecting it to change the job market. Our results show that these attitudes went with different predictions about what other developers would believe. We did not ask participants to explain their predictions, so we cannot say why.

## **What this means for developer tools**

When researching AI adoption, ask separately whether people enjoy using a tool, find it valuable, feel capable with it, and expect their colleagues to accept it. An enthusiast can still expect adoption to move cautiously. Someone who sees substantial personal value can also expect widespread concern about employment.

For product teams, the task differences are the most useful result. Ask which activities developers are ready to delegate and under what conditions. A generally positive attitude toward AI may say little about readiness to hand over a specific workflow.

For researchers, the next step is to measure task-specific experience alongside expectations about colleagues, and follow forecasts over time. That would help test whether the cautious forecasts among AI enthusiasts recur in a larger sample.

Thank you to everyone who contributed forecasts and completed the research questionnaire.

Methods, additional results, and downloadable data

#### Questions, forecast selection, and scoring

Fifteen questions have official resolutions: ten developer-survey percentages, four benchmark results, and one question about a coding tool introducing a first-party brain-computer interface (BCI) integration. Three additional benchmark components were annulled. We scored numeric forecast distributions rather than just their medians, used Brier loss for BCI, and kept the last valid pre-close submission even if it had expired. We separately checked forecasts still active at close. The resulting research score is not the official tournament score, and a four-benchmark peer-score sum cannot establish final winners.

Our June 2025 announcement described an earlier round and a plan to use expert judges. For the 2026 round analyzed here, we moved to questions with predefined, source-based resolution rules: Developer Ecosystem percentages, published benchmark results, and a specified first-party BCI integration. Administrators still needed to check the evidence. Three benchmark components were annulled, illustrating the difficulty of setting stable rules for rapidly changing evaluations.

#### Survey coverage

The research questionnaire yielded 60 complete respondents with reliable forecast links. Topic-level samples vary because people answered different forecasting questions; the six-task comparison uses 45 complete survey respondents who forecast every task.

#### Survey associations and sensitivity checks

Across the six delegation tasks, interest/enjoyment had a correlation of −0.41 with the combined forecast measure, using 45 respondents. The focused analysis examined eight measures: coding experience, confidence using AI, expected ease of use, interest/enjoyment, personal value, personal job security, the number of AI tools ever used or tried, and the number of imagined AI roles. We compared these with six forecast-content topics and two accuracy domains. This analysis was developed after the broader exploratory screen.

This pattern was not carried by one task alone. It remained negative when we left out any one of the six tasks, when we used first rather than last forecasts, and when we restricted the comparison to forecasts still active at close. Including respondents who forecast only some of the tasks also gave a similar direction.

Imagining more AI roles was associated with a lower forecast for delegation of understanding recent code changes (correlation -0.41, 45 respondents). The correlation was -0.44 using first forecasts and -0.40 among the 30 respondents whose forecasts were still active at close. Role breadth was also associated with lower cloud-AI-readiness forecasts.

The same interest/enjoyment measure had a different relationship with another topic: respondents scoring higher tended to assign a higher probability to a coding tool introducing a first-party brain-computer interface integration. They also gave lower estimates of how many developers would believe AI will replace human developers or reduce demand for them. Personal enthusiasm was therefore associated with different expectations on different topics.

BCI officially resolved No. The median last-submitted Yes probability was 3%, so a typical forecast assigned little probability to the event that did not occur. Respondents with higher interest/enjoyment tended to assign higher Yes probabilities, which means lower accuracy on this question.

#### What was associated with more accurate forecasts?

We assessed accuracy by comparing predictions with the official outcomes. This is different from measuring how optimistic a forecast sounded.

More frequent updating went with better accuracy on the percentage questions, but the result changed when we included a question that many people answered on its own. Participants had forecast different sets of questions, making their average scores difficult to compare. Coding experience and confidence in using AI did not show clear accuracy advantages. We cannot yet identify a reliable profile of a successful forecaster.

Combining forecasts was more promising. Among forecasts still current when the challenge closed, the community forecast had lower error than the average individual on all 15 resolved questions. Some individuals still did better. Because those forecasters contributed to the community estimate, this is a comparison within our dataset rather than an independent test. The official tournament leaderboard provides another concrete example: the Community Prediction scored 525, matching the displayed score of the second-place forecaster and trailing only the winner’s 529.

#### Benchmark forecasts and accuracy comparisons

Among the four benchmarks with official numeric resolutions in the exports, the median last-submitted forecast was below the eventual result on three: ARC-AGI-2, OSWorld Verified, and Remote Labor Index. It was slightly above the GSO OPT@1 result. For example, the OSWorld median was 87.0% against a resolution of 90.2%. Benchmark-specific rules matter when interpreting these numbers; they do not by themselves describe reliability in a developer’s everyday workflow.

Some individual questionnaire items related to particular benchmark forecasts, but the broader topic analysis did not reveal a consistent link between enjoying AI and forecasting higher benchmark performance. That is another reason to distinguish interest/enjoyment, personal value, and expectations about a specific capability.

We also kept forecast content separate from accuracy. Giving a higher adoption forecast is not automatically a better forecast. On the 14 numeric questions, more updates were associated with somewhat better scores (correlation 0.20, 188 forecasters). Including BCI changed that overall estimate to -0.10 among 292 forecasters; it was no longer clearly different from zero in the raw analysis. Coding experience and self-rated confidence in using AI did not show clear accuracy advantages in this sample. The survey data are too limited to establish a reliable profile of a successful forecaster.

#### How much confidence should we place in the found patterns?

This was a small, voluntary sample, and we explored many possible relationships. That increases the chance of finding patterns by accident. The six tasks also share respondents, so they are not six independent replications. A related pattern appeared in the question about possible AI roles, such as assistant, reviewer, teacher, and copilot. Respondents who imagined AI in more roles tended to predict less willingness to delegate the understanding of recent code changes. The question measured how people pictured AI helping them, rather than how many of those roles they actually used. Overall, the patterns are worth investigating; its size and consistency still need testing in another sample.
Together, these exploratory patterns suggest a question for future research: how do people separate their own enthusiasm for AI from their expectations about other developers’ acceptance of it?

*I also interviewed [Christian Williams](https://www.linkedin.com/in/christian-williams-a08396137/), Director of Communications and Data at Metaculus on the JetBrains Research Podcast, going into more detail about what I talked about in this post.*

[Watch the interview](https://youtu.be/T194OJnWy6A)
