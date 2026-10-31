---
title: "Claude Code：别再给Claude过多提示词了..."
source: "机器之心"
category: "人工智能"
score: 73
published: "2026-10-30T18:33:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651071154&idx=2&sn=8883e8611c44cb9dc05fb1a9c0ec7f2c"
tags: ["Addy Osmani", "过度提示", "验收标准"]
---

# Claude Code：别再给Claude过多提示词了...

Claude Code团队成员Addy Osmani撰文建议减少过度提示，让模型自行检查任务是否完成。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651071154&idx=2&sn=8883e8611c44cb9dc05fb1a9c0ec7f2c)

## 内容

原创 关注大模型的 2026-10-30 18:33 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d27915d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5L8bhP5dIqF7icdCwDicVFdHc8mEtlerSmMaFgtDlyqCU6tkic2slYCCBXmdqaicvGiaibOrlML3R6x5eLFsTZvf9lMQC18Dlo4rjb71dTiblodUHQ%2F0%3Fwx_fmt%3Djpeg)

与 AI 俱进

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=97ed75af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKmXPKA19gW889cR13aBX42evqQIRibKlicoCrHPEpT0tQiceNphESCa2eJTqstP8G0yqMTkeMFrOGue6kOyCKdTkA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

机器之心编辑部

模型能力在变化，使用它的方法也需要跟着更新。

最近，Anthropic Claude Code 团队成员、谷歌前工程总监 Addy Osmani 发了一篇长文，谈到一个许多用户可能都有的习惯：给 Claude 写了太多提示和指令。

文章标题就开宗明义：你大概率一直在「过度提示」Claude。随着新一代模型能力提升，过去那套事事交代、逐步指导的使用方式，也到了重新调整的时候。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=da92a4af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5L8bhP5dIqGWrzXywX7seS16W8EhGNAJ5Rsmjr2XZEfuDj3k1HVxZnOSX2icFn20DbaiaIv8ZAeXdaJVVHPPP7vBU7LdQibtrWeLtQicxXjZibts%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

* 原文链接：<https://x.com/addyosmani/status/2115688494865465370>

使用 Opus 5.5 时，Osmani 建议先尝试一种简单的方式：用一条提示说清楚想完成什么，以及 Claude 应该如何检查自己是否完成了任务，然后放手让它去做。推理强度可以从 /effort medium 开始，再根据实际情况调整。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=67a310cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5L8bhP5dIqE7HaQUhOm81O2HXDs5TCMnGQWZU6EZaSHnyictbvaUeVg9EU3ia7y7oGu6KiaSjRSHKRsmP7ibuiaogEzOmZ9vVZoVlgCQGG3yC6rs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

如果用户自己还没想清楚需求，可以先让 Claude 不断提问，直到它掌握的信息足以写出一份需求说明，再新开一个会话，照着这份说明开展工作。

其中，验收标准值得多花些心思。Claude 认为任务结束后，会自行停下来；如果它能够运行检查，用「通过或不通过」来判断结果，或者围绕某个明确的数值目标进行验证，并且能读懂检查报告，就可以根据结果继续修改和检查。

有了可执行的验收标准，模型才能更独立地推进任务，用户也能减少中途介入。对于需要长时间在后台运行的任务，还可以用 /goal 设定条件，由另一个模型在每轮结束后检查是否达成。

至于用户在过程中何时介入，沃顿商学院的管理学副教授 Ethan Mollick 补充了一个建议：在任务中设置阶段性检查点（checkpoint），让模型汇报初步想法或展示原型。

![飞书文档 - 图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e021cfd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqE0pQQiaaITDujXXnFZKCgZ12Wxo5HGj9Uw9eR4c9ptlAD3rsiaAPnyb0T9mgL1tVTczAGhOFCIYYibhmToXmln43gnDcnrfsNyhU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

那么提示词可以精简到什么程度？

Osmani 在文中提到，针对 Claude Opus 5 和 Claude Fable 5 等模型，Claude Code 曾删掉超过 80% 的系统提示词，其编程评测表现没有出现可测量的下降。他也建议用户在新模型发布后，拿自己的指令做一次类似实验：先删掉一部分，看看模型在哪些地方遗漏了要求，再把相关指令补回来，/doctor prompt-audit 命令可以帮助找出那些针对旧模型编写的提示。

简而言之，提示词也需要定期清理，长期积累下来的规则可以重新验证一遍。

![飞书文档 - 图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ca76d19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqEfM9wkFA8TiaxsF4ic8MqXzFAVrDh0FQoKEhlms8DFV3rMn68OsVJO3q2PqttVEXT8HOuibuIy8yPGTqeGiaic6u6tGt21LugrDKFs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

类似的调整也适用于子智能体，Claude 已经会自行分派工作，通常可以让它自己安排。遇到全面审查、代码迁移这类工作量大、能够独立开展的任务时，再明确要求它拆分并行处理。对于小任务，调用多个子智能体会增加成本和等待时间，因此仍需要看任务本身是否值得拆分。

在 Osmani 看来，子智能体适合并行处理任务、提供第二意见，使用数量需要与任务规模相匹配。根据他的观察，用户自行搭建智能体时，一个配备合适技能的智能体，就可能取得更好的结果，而且成本更低、响应更快。

如果希望合上电脑后任务还能继续，Osmani 推荐使用 Claude 云端会话。用户可以从 claude.ai/code、Claude 应用，或者通过 claude --cloud 启动。云端会话会在独立虚拟机中重新克隆代码仓库，所以开始前需要先把本地提交推送到远端。之后可以用手机查看进展、回答会话中提出的问题，最后检查代码差异并创建 PR。需要用到本机专属资源的任务，则继续留在本地执行。

![飞书文档 - 图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c38b5acd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqEO2cEjacsZL904vhKPUGiasSj7NodPoKjictpvxpf3I24pqpDKSPGfkYTFleaf0hkWvVyuj8juUK4CMEMceu5sG3xphzDBZHjXM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

进一步同时运行多个会话时，管理工作也会随之增加：每个会话在做什么，哪些已经完成，哪些还在等回复，都需要跟踪。因此，Osmani 建议，先让一个会话能够独立完成任务，再考虑同时运行多个会话。如果每项工作都需要频繁介入，多开会话也会增加用户来回切换和协调的时间。

![飞书文档 - 图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7d5584e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqGjoAqdhZEmmaL7oeSgShoBK2we5YELCQuatd037NQgFvddMXCtAY9licDT74zr9pc0DcEgYtKGe8zjyqNticWAjmVlXgkTfdPuw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Claude Code 的 Projects 功能，承担了其中一部分管理工作。一个项目相当于一段长期持续的对话，用户可以把陆续出现的问题和任务贴进去，Claude 会为每项工作创建独立线程，通常通过云端会话并行处理。用户交代过的项目要求，会应用到之后的新线程；Overview 总览页则集中展示任务进度、可以审查的 PR，以及等待用户回应的事项。按照文章的介绍，Projects 当时正在面向 Pro 和 Max 用户公开测试。

随着更多执行工作交给模型，用户需要把注意力放到结果核验上。近期版本的 Claude Code 已将自动模式设为交互式终端会话的默认启动方式，由分类器评估 Claude 的操作。Osmani 提醒，自动模式仍有局限，逐次批准权限提示也需要认真判断。他给出的建议是，Claude 汇报完成时，让它展示执行过的命令和输出，或者提供截图，方便核对实际结果。

代码审查也可以先让 Claude 跑一轮。Osmani 透露，在 Claude Code 团队，多数改动都会先由 Claude 至少审查并修正一次，再交给人工查看。用户可以使用 Team 和 Enterprise 套餐中的 Code Review，也可以用更轻量的 /code-review，让一个没看过当前对话的子智能体检查代码差异。另开一个会话、提供需求说明，同样可以获得一次独立审查，审查时可以要求它重点关注需求和功能，把代码风格放在次要位置。

文章最后，Osmani 建议用户每隔几个月，就重新检查一次自己的工作方式：哪些提示已经可以精简，哪些任务能够交给模型独立完成，哪些结果仍需要人工核验。

![图片](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651071154&idx=2&sn=8883e8611c44cb9dc05fb1a9c0ec7f2c)

© THE END 

转载请联系本公众号获得授权

投稿或寻求报道：liyazhou@jiqizhixin.com

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b13f9105&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA3MzI4MjgzMw%3D%3D%26mid%3D2651071154%26idx%3D2%26sn%3D8883e8611c44cb9dc05fb1a9c0ec7f2c)
