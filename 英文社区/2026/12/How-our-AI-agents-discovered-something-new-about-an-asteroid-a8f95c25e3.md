---
title: "How our AI agents discovered something new about an asteroid"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-04T16:04:21+08:00"
link: "https://www.lesswrong.com/posts/wnWnZNvdMWnJyNpQZ/how-our-ai-agents-discovered-something-new-about-an-asteroid"
tags: ["Lossfunk", "智能体科研", "小行星2026 LO4"]
---

# How our AI agents discovered something new about an asteroid

Lossfunk称其AI智能体在筛查轨道数据时识别出小行星2026 LO4为金星共轨天体，并用Claude在旧图像中验证。

[阅读原文](https://www.lesswrong.com/posts/wnWnZNvdMWnJyNpQZ/how-our-ai-agents-discovered-something-new-about-an-asteroid)

## 内容

*This is a crosspost from our research blog:* [*https://letters.lossfunk.com/p/how-our-ai-agents-discovered-something*](https://letters.lossfunk.com/p/how-our-ai-agents-discovered-something)

2026 LO4 is an asteroid discovered in June whose whole orbit lies inside Earth’s (an “Atira”). It also shares Venus’s orbit: it’s a co-orbital of Venus, and **the first known one that never crosses Earth’s orbit.**

At [Lossfunk](http://lossfunk.com/), we’ve been experimenting with [how to accelerate knowledge](https://letters.lossfunk.com/p/a-lab-for-accelerating-knowledge), and our researchers started with the most basic thing possible: ask AI agents to make a novel discovery.

At an internal meeting, Rithin reported that his agent had flagged LO4 as a Venus co-orbital while screening public orbit data for known asteroids. In the same meeting, Yesh said his agent had found exactly the same thing.

On [27 November](https://github.com/Lossfunk/lo4-discovery/commit/352f64e7c00f2f17e16df9d40bf6fa8df3324795) we pushed an early summary to GitHub, marked provisional, because we weren’t sure how to check it. So Paras worked with Claude on a verification loop: take the orbit fitted to the 2026 observations, predict where LO4 must have been years earlier, and look for it in old telescope images. Claude found a faint, trailed object in a DECam image from September 2015, **right on the predicted track** (image below).

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/wnWnZNvdMWnJyNpQZ/jpvimfeazdgsewarw6xq)

Then came the reality check, twice. That 2015 sighting [had already been reported](https://groups.io/g/mpml/topic/2026_lo4_candidate_2015/122484050) on the Minor Planet Mailing List on 28 November by Hirosh and Gioele, who also found LO4 in images from May 2015 and 2022. And as we were preparing to announce, we found the discoverers’ preprint, posted 30 November: “[Discovery of an Atira Class Venus Co-orbital Asteroid: 2026 LO4](https://arxiv.org/abs/2612.00135)”.

When we emailed the lead author, Scott Sheppard, he told us their paper had been accepted by The Astrophysical Journal, and that his team had recognised LO4 as a Venus co-orbital within days of discovering it in June. They hadn’t published it yet.

**So it’s their discovery, not ours, and we congratulate them**. The hard part, finding and tracking the asteroid, was theirs; our agents worked from the orbit their observations produced.

Here’s the timeline of how our agents found that LO4 is a co-orbital of Venus.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/wnWnZNvdMWnJyNpQZ/ne93onqxtg2mzfebkjbm)

What matters to us is this: working from public data alone, **our AI agents independently reached the same conclusion the astronomers had reached privately, before anyone had published it.** To us, that’s an important and encouraging data point about what these agents can do.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/wnWnZNvdMWnJyNpQZ/cldjmwbeu2ik3c4uxmwi)

Our executive summary, code and a map of every claim (including what we got wrong): <https://github.com/Lossfunk/lo4-discovery>

  
  
[Discuss](https://www.lesswrong.com/posts/wnWnZNvdMWnJyNpQZ/how-our-ai-agents-discovered-something-new-about-an-asteroid#comments)
