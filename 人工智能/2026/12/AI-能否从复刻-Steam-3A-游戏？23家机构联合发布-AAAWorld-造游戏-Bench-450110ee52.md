---
title: "AI 能否从复刻 Steam 3A 游戏？23家机构联合发布 AAAWorld 造游戏 Bench"
source: "魔搭ModelScope社区"
category: "人工智能"
score: 80
published: "2026-12-02T21:19:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516355&idx=1&sn=44b1d12b77595ef061a646a2b1d2066d"
tags: ["AAAWorld", "游戏生成Bench", "玩家评分"]
---

# AI 能否从复刻 Steam 3A 游戏？23家机构联合发布 AAAWorld 造游戏 Bench

InfRec 联合新国立等23家机构发布 AAAWorld 基准，让编程 Agent 据提示词复刻 Steam 游戏场景，63位玩家对979个版本给出11794条评分，GPT-6 Astra 三档玩家评分均第一但中等档仅达参考体验48.21%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516355&idx=1&sn=44b1d12b77595ef061a646a2b1d2066d)

## 内容

魔搭ModelScope社区 2026-12-02 21:19 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ae7bb49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSAEqmsuEMFwo86QicmYBXz0mOyndVjxUAfticrRzCQib4YxSicegTSiazGdyfqzg2AtNZPS4pMFvd1AIib5KuXnicakw8vRianVibzibSp0%2F0%3Fwx_fmt%3Djpeg)

InfRec联合新加坡国立大学等机构发布AAAWorld基准，通过让玩家试玩AI根据提示词生成的Steam游戏场景，揭示自动评分与玩家体验存在显著差异，且玩家反馈比自动检查更能有效提升游戏质量。

InfRec（Cardinal AI Lab）联合新加坡国立大学等机构发布 AAAWorld，从 1,001 款 Steam 游戏中选取核心玩法，让编程 Agent 根据一条提示词生成可在浏览器里玩的场景。主实验收集了 63 位玩家对 979 个可玩版本的 11,794 条有效评分。在 OpenCode 的单轮评测中，GPT-6 Astra 在三个难度档的玩家评分均排名第一，成绩最好的中等档也只达到参考游戏体验的 48.21%。

* 项目主页：

  <https://bench.cardinal-agi.com/aaaworld>
* 论文：

  <https://modelscope.cn/papers/2611.38800>

* 数据&模型：

  <https://modelscope.cn/collections/InfRec-Cardinal/AAAWorld>

**01**

**题目从哪儿来**

每道题用一条提示词交代要借鉴的玩法，再让编程 Agent 用 Three.js 写一个能独立运行的 3D 或 2.5D 场景。拿赛车题来说，《Need for Speed Unbound》给出了街头赛车的玩法方向，具体的赛道、车辆、界面和代码都由 Agent 自己做。1,001 款参考游戏里，有 135 道题进入开放集，其中 15 道挑战题用来比较不同的运行环境和改稿方式。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=07d12a5a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZT3IfuIoDPVyicQ4o81sG9VOicFUia9XpI2ybWE8XQqyTjowRVh9UeXytuqRy9fXzzaGpU8gZkG3w9LDDr0qQZRFxTuiaiaAZ29xicN0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

演示视频中的赛车题。右侧是按题目生成的独立场景

玩家先看参考游戏的说明和视频，再上手玩生成版。他们不知道用的是哪个模型和哪套运行环境，只根据试玩来判断生成版达到了参考作的几成。这项 0 到 100 分的指标叫参考达成率（RA）。稳定性、可玩性、画面和操作反馈另行评级。每次有效游玩的中位时长是 73 秒，每个版本至少有 10 条有效评分。  
另一套自动评分叫 Auto。GPT-6 Astra 在 Codex 中通过 Playwright 打开网页，检查画布是否显示、能否开始游玩、有没有挡住流程的报错。通过基本检查后，它再按 41 项功能清单打分，满分 100。

**02**

**同一道题，两套评分排出了不同名次**

在 OpenCode 的单轮评测中，GPT-6 Astra 在简单、中等和困难三档的玩家评分均排在首位。简单档有 8 个模型参评，中等档和困难档分别只有 4 个和 2 个模型晋级。简单档有一组对照很清楚：Opus 5.5 的 Auto 均分是 86.75，高于 Astra 的 81.95，玩家给 Astra 的 RA 却高出 5.66 分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4233790&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTQcQE0sxCqQkuk0ibTSJemOBafXr5afapibowZR1qlQCknhcuI0JeQ99EqCOQhn6qYC0n7nQznGagkVxQxt6d5M3Dic8UqBdWcXs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

参考《Gang Beasts》的任务里也出现了相反的名次。两个版本都能开打。Astra 把屋顶全景和按键说明放在同一屏，Opus 5.5 把镜头拉近，让角色更显眼。这一题，自动检查给 Opus 5.5 的分更高，玩家给 Astra 的分更高。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9eaed324&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQJdPDf77pEIguwqgr0PRPf9KXhMsjHGAicDxkRcriaUwbVGVeKibV3rbDtcEl9elVFNRpI0XUfibhibYicjdEibP2wauIeA0JTovt9hs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

上图为 GPT-6 Astra 生成的版本，下图为 Opus 5.5 生成的版本

把 979 个可玩版本按 Auto 和 RA 分别排序，两份排名的相关系数是 0.174。只看 Auto 达到 80 分的 715 个版本，这个值降到了 0.025。用 Auto 先筛掉打不开或无法游玩的版本有实际价值，剩下的版本再按功能分排，顺序就和玩家的评价关系很小了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98fa7528&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSwbmxMHhibgIQJJls8YeaUTenhrlt7mpcIb0dgHcte5m0O3sjq3kqttCqmbm6vwV1lIIy1L8JibWlOH64CpicZUvx6OLgGGzjhZA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

单轮排名也随题目和运行环境变化。在 15 道挑战题上，用 OpenCode 的 Opus 5.5 平均拿到 46.71% 的 RA，高于同一环境下 Astra 的 41.85%。再看那道赛车题，同一条提示词交给 Astra，OpenCode 版本拿到 48.0%，Prime 版本拿到 16.5%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c7e14d65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQ7Wq9M0kmXVxKrftD5h4lMlj5TzuZrR62fxdBO3d867egAOCOtlxGtXjyriaD6qicibG6fO4RhhFPy7p3SOUSewnIvpQx1cmBAJE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**03**

**把试玩意见交回给模型**

试玩 Codex 生成的初版赛车游戏时，有玩家按下 A 键，车却往右偏。这个版本的 RA 是 32.3%。看过玩家反馈后，Astra 把左右转向改对，还在屏幕上加了弯道和方向提示。第二版升到 47.5%，仍有玩家觉得转向反应偏弱。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=909d07f4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZQJ8cM3jrcR8jtEFdE9vapb1AuqjPBOuw9bgnDa5vnTtOdt1eBPxojeadbgB5A7sIO15ibJcVgBzqYSU1CMl1Aq9KwjgN87MH6Y%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

15 道挑战题都做了四轮评测。每道题分别使用 Codex 和 OpenCode，各自从同一个初版出发，按四种方式再改三轮：给固定提示、回传 Auto 检查报告、给开发者点评、给玩家评分和评论。到第四轮，收到玩家反馈的版本，RA 平均涨了 5.06 分；照 Auto 报告改的版本，Auto 涨了 3.97 分，RA 却跌了 3.35 分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=052a0b22&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZTysnfMUffg0Wy8Np2BQaYNgT4BGDqkyTLeQu6HgZrD9pFIJ4qFqJ3YOreDLY9icMMc6xqTYSribmW0IhoCEAZ8oaP5bNFeNmRSc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**04**

**训练一个能自己试玩的评审**

为了减少大规模评测中的人工打分工作，AAAWorld 训练了 GRA-35B，让它根据试玩回放预测玩家评分。实验把 255 个参考游戏家族分到训练、验证和测试集，用校正过评分者宽严差异的人类评分作为训练目标。几位模型评审看同一组试玩画面时，GRA-35B 在测试集上的平均绝对误差是 7.45 分，未针对这项任务训练的 Astra 是 24.82 分。两者给版本排出的名次与玩家排名的相关程度接近，训练后的明显变化是分数更接近玩家打出的分值。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=26fc50de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZTaWcy64VslM2f7mkRaWDq7UXiaIr7vjoRkFkGaHsusu97rNNBOWQqI00fBCQ407NGmuVoceKJr2NlJNibOzGQnicowj8IyfJ0Mns%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

GRA-GRPO-9B 先自己试玩，再根据游玩记录打分。在这项测试里，它的评分平均偏离玩家 7.85 分，同样自己试玩的 Qwen3.5-9B 偏离 34.62 分。

**05**

**写在最后**

为什么 AI 生成的游戏能正常运行，玩起来却很怪？AAAWorld 用商业游戏作参照，让玩家试玩由一条提示词生成的场景，再用几轮修改检验不同反馈的作用。模型已经能交出可玩的初版，要缩小和参考作的差距，还得找准下一轮该改什么。实验里照着 LLM 自动检查的报告改，功能分涨了，玩家评分却降了。一个推理游戏能一路点到通关，恰好可能是它最大的问题。只有说清楚玩家在哪一步遇到了麻烦，才能指导 Agent 迭代出完成度更高、玩家体验更好的游戏。

点击阅读原文，即可跳转合集~

---

👇 2026魔搭开发者大会

与全球主流开源模型、AI 工具的核心作者面对面

即刻报名

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7846d6f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTrq0PLqoibxzCJUCzsLQ6K7TPiaibRpCMraZQ0Tps4kS1BAegxe4ibXxTChp2EqSy0ZTicpibjyODQbfJQnBdibqfNfgfLkB6ITrtsqk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D6)

[阅读原文](https://modelscope.cn/collections/InfRec-Cardinal/AAAWorld)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e6401703&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247516355%26idx%3D1%26sn%3D44b1d12b77595ef061a646a2b1d2066d)
