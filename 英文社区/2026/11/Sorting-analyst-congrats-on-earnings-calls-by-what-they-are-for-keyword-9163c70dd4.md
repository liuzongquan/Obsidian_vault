---
title: "Sorting analyst \"congrats\" on earnings calls by what they are for: keyword rules vs a classifier?"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-01T15:31:08+08:00"
link: "https://discuss.huggingface.co/t/sorting-analyst-congrats-on-earnings-calls-by-what-they-are-for-keyword-rules-vs-a-classifier/191286"
tags: ["财报电话会", "文本分类", "分析师祝贺"]
---

# Sorting analyst "congrats" on earnings calls by what they are for: keyword rules vs a classifier?

基于59,306份财报电话记录，用关键词规则分类分析师祝贺句，并对照其与股价相对SPY走势的关系。

[阅读原文](https://discuss.huggingface.co/t/sorting-analyst-congrats-on-earnings-calls-by-what-they-are-for-keyword-rules-vs-a-classifier/191286)

## 内容

I looked at the “congrats on the quarter” opener analysts use on earnings calls, across 59,306 call transcripts from 3,562 US-listed companies (2020 to 2025), and lined each call up against the stock’s move against SPY. The text side turned out to be the tricky part, so here is the method and a question.

**Detection.** An analyst turn counts as a congratulation when “congrat” appears in its first 400 characters, and each analyst counts once per call however many questions they asked. 12.7% of the 351,985 analyst appearances congratulated someone, and on 60.4% of calls nobody did.

**Classification.** Many congratulations are not about the quarter at all: they are for a promotion, a retirement or a deal. So I took the sentence containing “congrat” and sorted it with rules into four classes:

* people: a role, promotion, retirement, welcome or farewell
* results: the quarter, results, year, guidance, execution or progress
* deals: an acquisition, offering, approval, launch, contract or trial data
* not specified

A sentence that mentions both a person and the results counts as people.

**Spot checks.** In a random sample of 25 labelled results, all 25 were about the quarter, the results or the company’s progress. Of 25 labelled people, 20 were about a person; the rest were general wishes such as “good luck”.

**Why the split matters.** Calls where three or more analysts praised the results beat SPY by the next day’s close 64.6% of the time, against 44.3% with no congratulations. When the only congratulations were for a new role or a retirement, it was 47.0%, about the same as none. An executive saying “great question” carried nothing (49.5% vs 49.1%). It is a verdict rather than a forecast: analysts have read the same release the market is trading on, and over the next 60 sessions the gap mostly closed (43.2% vs 47.5%).

Full write-up with the method and charts: [What "Congrats on the Quarter" Tells You About a Stock - Equibles](https://equibles.com/research/what-congrats-on-the-quarter-tells-you-about-a-stock)

The question: the people class is the weakest (20 of 25). Has anyone had better results with a zero-shot NLI model or a small fine-tuned sentence classifier for “what is being congratulated” in conversational transcripts, compared with keyword rules? Speech-to-text noise and sentences that praise a person and the quarter at once are the cases I am least sure about.

Data: earnings call transcripts and daily prices, processed by Equibles.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/sorting-analyst-congrats-on-earnings-calls-by-what-they-are-for-keyword-rules-vs-a-classifier/191286)
