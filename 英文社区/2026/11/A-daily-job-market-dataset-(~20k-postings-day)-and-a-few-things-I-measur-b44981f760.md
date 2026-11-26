---
title: "A daily job-market dataset (~20k postings/day) and a few things I measured with it"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-11-26T20:57:04+08:00"
link: "https://discuss.huggingface.co/t/a-daily-job-market-dataset-20k-postings-day-and-a-few-things-i-measured-with-it/192680"
tags: ["招聘数据集", "Ghost posting", "ATS扫描"]
---

# A daily job-market dataset (~20k postings/day) and a few things I measured with it

开发者发布每日约2万条招聘贴的数据集，并统计出约23%为陈旧岗位、初级岗薪资披露率仅约2%等现象。

[阅读原文](https://discuss.huggingface.co/t/a-daily-job-market-dataset-20k-postings-day-and-a-few-things-i-measured-with-it/192680)

## 内容

I run a personal job-discovery pipeline that sweeps roughly 20,000 postings a day from public ATS boards (Greenhouse, Ashby, Lever, Workable), free job boards and LinkedIn lanes. I have published the output as a dataset on the Hub: [Reaver1000/job-market-daily · Datasets at Hugging Face](https://huggingface.co/datasets/Reaver1000/job-market-daily)

What is in it:

* one snapshot per day, deduped by URL
* a history table of every posting ever observed, with the sweep dates it was first and last seen in, so reposts and churn are visible rather than guessed
* companion scans: junior-titled ads with their parsed experience bars and named technologies, and pay-transparency signals per ad

A few things I have measured with it so far:

* Ghost postings: about 23% of the “live” market is 60 days old or older; the oldest ad still up dates from 2021.
* Junior reality: on employer boards, 88% of junior-titled ads state no years bar at all, and senior ads name more technologies than junior ads do.
* Pay transparency: juniors see a salary number about 2% of the time versus 17% for seniors. The strongest predictor of disclosure is which ATS the company runs (Ashby boards ~48% versus Greenhouse ~2%).

The scan code is public and re-runnable on any day’s snapshot, and there is a live dashboard over the same data that runs fully client-side, no server: it fetches the latest CSV and aggregates in your browser. <https://reaver1000-job-market-dashboard.static.hf.space>

Genuine question for the community: what would you want measured next from a dataset like this? Posting-lifetime survival curves, text-to-SQL benchmarks over messy real-world data, something else entirely? I am looking for the next useful cut, and I would rather build what people would actually use.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-daily-job-market-dataset-20k-postings-day-and-a-few-things-i-measured-with-it/192680)
