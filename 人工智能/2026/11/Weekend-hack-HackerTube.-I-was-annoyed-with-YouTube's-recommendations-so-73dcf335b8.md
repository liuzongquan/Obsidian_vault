---
title: "Weekend hack: HackerTube. I was annoyed with YouTube's recommendations so I had Claude filter down 4..."
source: "Andrej Karpathy(@karpathy)"
category: "人工智能"
score: 81
published: "2026-11-02T02:14:46+08:00"
link: "https://x.com/karpathy/status/2116957135661945283"
tags: ["Karpathy", "HackerTube", "Claude Opus 5.5"]
---

# Weekend hack: HackerTube. I was annoyed with YouTube's recommendations so I had Claude filter down 4...

Karpathy用Claude Opus 5.5在约2小时内从4300万条HN评论中筛出6454个高推荐视频，做成HackerTube站点。

[阅读原文](https://x.com/karpathy/status/2116957135661945283)

## 内容

Weekend hack: HackerTube. I was annoyed with YouTube's recommendations so I had Claude filter down 43M comments over 20 years of HN to 6,454 videos that keep being recommended. \*Significantly\* better viewing experience, ~2 hours with Opus 5.5:  
[hackertube.org](https://hackertube.org/)  
  
- Excellent recs without any logins (state is kept in local browser session)  
- Thumbnail is a representative frame from middle of the video instead of the super duper A/B test hyper-optimized user uploads  
- Underlying data from the comment analysis as one zip file, point your Claude at it and ask for your own version  
- HackerTube Longs ✊  
  
A bit more on the process:  
I use Claude Code (desktop app for Mac), Opus 5.5 on Medium effort as my default. I only talk to Claude and have it do everything, the only "manual work" I helped with in tandem was in the browser (reminiscent of MenuGen): 1) I had to create some kind of API key from Google Cloud UI to query YouTube for video metadata, 2) I booted up a VPS box for serving and 3) I bought the domain name. Once the box was up I gave Claude the IP and told it update, secure, harden, deploy and optimize the code, and it did the whole thing.  
  
Many awesome projects that would have normally taken weeks/months even can now be few-shotted for breakfast. What else are we not thinking of.

![Tweet Image](https://pbs.twimg.com/media/HWDnuuCaIAA__wa.jpg)

💬349🔄354❤️4793👀171245📊1155
