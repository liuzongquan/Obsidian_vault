---
title: "Autocast: Metaculus' AI forecasting agent"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-03T04:30:37+08:00"
link: "https://www.lesswrong.com/posts/oiPMkca25zgcdJTBC/autocast-metaculus-ai-forecasting-agent"
tags: ["Autocast", "Metaculus", "AI预测Agent"]
---

# Autocast: Metaculus' AI forecasting agent

Metaculus推出AI预测代理Autocast，可将问题细化为精确表述并调用前沿模型给出预测与理由。

[阅读原文](https://www.lesswrong.com/posts/oiPMkca25zgcdJTBC/autocast-metaculus-ai-forecasting-agent)

## 内容

Personal note before the cross-post begins: It's great that good forecasts now take minutes and are available from several sources, including [FutureSearch](https://futuresearch.ai/). I think this is a real boon for epistemic security, that when a claim starts to spread or you're up against a difficult and time-sensitive decision, you can quickly check your gut against calibrated probabilities and auditable reasoning. Competition is good, and having several tools to draw on is good so there's no single point of failure. So we’re adding our own tool, [Autocast](https://autocast.metaculus.com/), to the mix. You can just prompt a base model or try your own hand at making a harness, but empirically[[1]](https://www.lesswrong.com/posts/oiPMkca25zgcdJTBC/autocast-metaculus-ai-forecasting-agent#fnfzo1j52twyb) Autocast is probably better. We've also worked hard on the question-refinement process[[2]](https://www.lesswrong.com/posts/oiPMkca25zgcdJTBC/autocast-metaculus-ai-forecasting-agent#fnzfa6n4rylys); making the models' reasoning extremely legible; and interoperability with the Metaculus platform and our modeling tool, [Radiant](https://radiant.metaculus.com/). So try it and let us know what would make it more useful and trustworthy for your decision- and sense-making.

~Molly

---

Metaculus’ mission is to build infrastructure for navigating pressing questions about the future. We’re known for our public forecasting platform, where nearly 5 million predictions have been made over the last decade. Across all our products and services we aim to make forecasting not just a thought exercise, but a practical tool for pursuing a better, more informed future.

Today, we’re launching a new AI forecasting agent called Autocast. You ask Autocast a question in plain English, it helps you refine the question into its most pointed form, and then calls upon a selection of frontier models to generate a prediction alongside its rationale. Outputs are generated in minutes and are comparable to those of Pro-level forecasters.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/oiPMkca25zgcdJTBC/cseycxizlgxnivtk9gw9)

Want to try Autocast for yourself? [**Sign up now**](https://autocast.metaculus.com/) to get one month of our Starter subscription free, no credit card required.

Autocast was designed for its practicality. Unlike prediction markets, which cover a small pool of popular topics, Autocast can forecast questions as specific as you need. It also can be carried out much faster than traditional forecasting, meaning that it can be used as a tool for guiding discourse and decision-making at the speed that they happen. Looking for a quick gut check on an investment strategy? A monthly update on the risk of supply chain disruptions affecting your business? A second opinion on whether the 30-year fixed mortgage rate will go down in the coming year? Autocast can forecast a wide range of scenarios with ease. We see it as a tool that can be used casually without sacrificing rigor -- something that shifts the cost-benefit of integrating forecasting into the way you make everyday decisions both big and small.

As a snapshot of what Autocast is capable of, we’ve included a sampling of real queries below. For each of these queries we start with a broad, relatable concern and then break that down into a handful of specific, measurable forecasts that paint a more detailed picture.

## How will AI impact the job market?

To begin to unpack this question, we can start by looking at near-future projections about AI capabilities. METR’s ‘Task-Completion Time Horizons’ -- a measure of how long a coding or research task an AI model can complete on its own -- is seen by many as a useful barometer for labor automation. Currently the leading model, GPT-6 Astra, is benchmarked at about 40 hours per METR’s [latest report](https://metr.org/blog/2026-11-20-q4-2026-capability-update/). What will this look like in a year’s time?

We asked Autocast, and its forecast places METR’s reported time horizon at [228 hours by the end of 2027](https://autocast.metaculus.com/questions/6f212f1b-9f97-4ed1-9ca8-89d15b6e35b7). Autocast assigns an 80% chance on the figure landing between 35 and 1,525 hours, a wide range that is attributable to models outrunning the tasks METR uses to measure them. Evolving upon the time horizons benchmark, in November METR introduced the METR Capability Index (MCI), which scores models across all of its task suites on a single scale. As of today, the leading model scores 859. Autocast expects the top score to reach [1,308 by the end of 2027](https://autocast.metaculus.com/questions/6e36ca18-6c4c-4457-9d98-a48143b548c3) (80% range: 975 to 1,798).

Both these numbers seem to back up the claim that AI is indeed progressing steadily, even if there’s a lot of uncertainty about just how much. But what does that mean for an everyday person looking for a job like software development? In a year’s time will there be fewer positions for hire? Conveniently, Indeed tracks this in an index of its software development job postings. In February 2020, the index was set to 100, and currently, it measures 81.7.

At the end of 2027, Autocast predicts it will reach [87](https://autocast.metaculus.com/questions/fa40b96b-065d-4935-99dd-965f9ba23c4e), about 7% above today. The 80% range is 61 to 122, encompassing both a retreat to the 2025 low (near 61) and a recovery surpassing the pre-pandemic baseline of 100.

According to Autocast’s forecasts, by the end of 2027, AI will be more capable, but there will be slightly more software development job postings. One way to make sense of these counterintuitive forecasts is to acknowledge that AI does stand to replace software development jobs, but only certain types. To further back up this claim we can look at Stanford’s Digital Economy Lab and ADP Research’s Canaries Dashboard, a survey of labor market trends using live payroll data. Currently, the dashboard shows that younger job seekers (age 22-25) in occupations most exposed to AI (e.g. software engineering) are experiencing an employment decline of about 21 percentage points relative to their peers in other jobs since late 2022. By the end of 2027, Autocast expects that gap to hold and widen slightly.

Autocast’s forecast for that gap is [22.9 percentage points in December 2027](https://autocast.metaculus.com/questions/1eb04d00-382c-475d-8b21-5f29e4f42a88), with an 80% range of 11.6 to 33.4. The same calculation on the lab’s June 2026 data gives about 21 points. Employment in the most exposed jobs is down about 11% since Nov. 2022, against growth of about 10% for peers in other jobs.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/oiPMkca25zgcdJTBC/h9gbcjiuxf16halmajsb)

## Will there be a serious cybersecurity incident in the coming years?

In 2026, many individuals shifted from being loosely to acutely concerned about cybersecurity. For a variety of reasons from geopolitics to increasing AI capabilities, the risk of a large-scale cybersecurity attack feels increasingly tangible. But what do the evidence, and the forecasts built on it, say?

One of the ways that a cyber incident might translate into harm is through the disruption of a core piece of infrastructure such as the electricity grid or water delivery systems. The open-ended nature of this type of attack can be hard to fit into a narrow forecast, but thankfully, Autocast is great at taking unstructured concerns and turning them into structured forecast queries.

We start by asking Autocast something we know is hard to forecast: “Will a really bad cyberattack on US infrastructure happen in the next 5 years?” Autocast then helps shape the question into a more measurable format that still gets to the heart of our original question: “I’ve assumed “really bad” means an attack on CISA-designated U.S. critical infrastructure that causes either a very large service outage or a death or hospitalization.” After further back and forth we establish a set of qualifying criteria, which includes a power outage affecting at least 100,000 customers at once; a drinking-water system serving at least 10,000 people issued a do-not-drink order; at least one death officially attributed as a direct result; cell or internet service loss affecting at least 10 million people for 12 consecutive hours; or a shutdown lasting at least 7 consecutive days of a major pipeline, port, or rail network, or a significant operating segment

Now that our query is refined we can press submit.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/oiPMkca25zgcdJTBC/oy7nddm14czljp1rbpsl)

As Autocast carries out its forecast, it searches the web for sources and looks for previous forecasts on Metaculus’s public platform. These inquiries are in service of establishing something forecasters call a base rate – the historical likelihood of a given thing occurring. In the case of cybersecurity, Autocast is quickly able to establish that no US cyberattack has yet met any of these criteria. The closest call came in 2021, when the DarkSide ransomware group attacked the Colonial Pipeline, leaving it shut down for about six days.

Autocast forecasts the chance of a qualifying attack by Dec. 1, 2031 at [54%](https://autocast.metaculus.com/questions/04778786-c039-45b1-9c88-64b740e08a39). The three forecasters behind that number landed at 44%, 48% and 69%. The forecast is pushed up by a few key factors: claims from US agencies that Chinese state hackers have pre-positioned themselves inside energy, water and communications networks; ransomware has brought pipelines and ports within a day or two of a week-long shutdown; and AI tools are making attacks faster and cheaper to run.

## Are everyday prices going up?

While it’s easy to fixate on looming issues like AI or cybersecurity, sometimes more quotidian matters, like the costs of everyday goods and services, are worthy of our attention. Autocast is a tool that’s just as capable of producing these types of forecasts, even when it’s constrained to a highly specific context. Let’s run through a few.

For many prospective homebuyers, an important question that changes the financial calculus and timing of their purchase is the fixed 30-year mortgage rate.

Currently this is 7.21%, according to Freddie Mac’s weekly survey of Nov. 25, 2026. Autocast forecasts that by the end of 2027 it will be [7.04%](https://autocast.metaculus.com/questions/0c062a50-d2c8-409c-b3e7-be00fd6bbeaa), with an 80% range of 5.68% to 8.33%. That is minimal change at most, and aligns with forecasts from Fannie Mae and the Mortgage Bankers Association, which are 7.1% to 7.2% for late 2027, respectively.

As for the price of eggs, a dozen averaged $2.32 in October 2026, according to the Bureau of Labor Statistics. Autocast’s median forecast for December 2027 is [$2.74](https://autocast.metaculus.com/questions/84cce6dc-98d4-420a-8db4-ac322a7011dc), with an 80% range of $2.09 to $4.80.

Much has been speculated about AI’s impact on the price of energy, especially in regions where there is a growing concentration of data centers. Unlike eggs and mortgages, which generally stay consistent over geographies, energy prices can fluctuate widely depending on location and timing. So long as specific criteria are set in the prompt, Autocast is capable of tailoring a forecast to whatever context you’re curious about.

In Virginia’s Loudoun County, the center of Northern Virginia’s data center corridor, for example, a household on Dominion Energy’s standard residential rate paid 17.9 cents per kilowatt-hour in Nov. 2026. Autocast forecasts [19 cents by December 2027](https://autocast.metaculus.com/questions/b2fbc8b6-75db-4a42-8e1c-d7c1bb8d8fe1), with an 80% range of 17 to 21 cents. Part of that increase is already locked in; Autocast found that Virginia’s utility regulator has approved increases that add ~$4.60 to a typical monthly bill for 2027.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/oiPMkca25zgcdJTBC/hpemmfmbcsstyehacdv7)

So, are everyday prices actually rising? By Autocast’s estimates, modestly and inconsistently. Mortgage rates roughly maintain current levels through 2027; eggs and electricity are forecast to cost more, but in each case the range also leaves room for prices to be lower. Forecasts don’t need to be shocking to be useful, and in some cases the more modest ones can be critical in decisionmaking. This is the type of value we’re excited to see Autocast provide.

---

*Want to try Autocast for yourself?* [***Sign up now***](https://autocast.metaculus.com/) ***to get one month of our Starter subscription free, no credit card required.***

1. **[^](https://www.lesswrong.com/posts/oiPMkca25zgcdJTBC/autocast-metaculus-ai-forecasting-agent#fnreffzo1j52twyb)**

   See the [latest results](https://www.lesswrong.com/posts/aE2tGcQ3gxgWRjkvf/futureeval-summer-2026-results-pros-beat-bots-gap-remains) from our AI forecasting benchmark, FutureEval, or FRI's [ForecastBench](https://www.forecastbench.org/).
2. **[^](https://www.lesswrong.com/posts/oiPMkca25zgcdJTBC/autocast-metaculus-ai-forecasting-agent#fnrefzfa6n4rylys)**

   Asking the right question is often the hardest part! We have a lot of practice in identifying and refining questions and we've built that into Autocast.

  
  
[Discuss](https://www.lesswrong.com/posts/oiPMkca25zgcdJTBC/autocast-metaculus-ai-forecasting-agent#comments)
