---
title: "求是 Skill：让 AI 先查事实，再动手、做验证"
source: "山行AI"
category: "人工智能"
score: 72
published: "2026-11-18T12:44:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491299&idx=1&sn=04370d9e62975230c6b794cb2e0aaa94"
tags: ["求是Skill", "Agent方法", "开源"]
---

# 求是 Skill：让 AI 先查事实，再动手、做验证

开源求是Skill，把先调查、再方案、后验证的做事顺序写成Agent可加载的方法包。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491299&idx=1&sn=04370d9e62975230c6b794cb2e0aaa94)

## 内容

原创 山行AI 2026-11-18 12:44 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e0615ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr5IfP2ib6GTXHiaw97zlEbjnict6bDY7sP4lsIrjMaLoDAdULIMt6g60qwZ26le7RJNVk6zbu1iateLOaCXgkXEHMUQYoD3MH5LZ1k%2F0%3Fwx_fmt%3Djpeg)

先调查，再给方案，做完还要验收。 求是 Skill 把这套做事顺序写成 Agent 能加载的方法包，适合排查

先调查，再给方案，做完还要验收。 求是 Skill 把这套做事顺序写成 Agent 能加载的方法包，适合排查复杂问题、规划项目和复盘工作。

它借鉴唯物辩证法与实践哲学，以“实事求是”为总原则，要求判断附依据，区分事实、推断和未知，验证后再说完成。

### 九种方法，各管什么

| 方法 | 用在哪里 |
| --- | --- |
| 调查研究 | 查第一手材料，补齐事实 |
| 矛盾分析法 | 找到当前最关键的问题 |
| 实践认识论 | 验证假说，根据结果修正 |
| 群众路线 | 整理多方反馈，再返回核对 |
| 批评与自我批评 | 对照成果查漏，给改进项 |
| 持久战略 | 分阶段推进长期任务 |
| 集中兵力 | 锁定一个主攻目标 |
| 星火燎原 | 先做稳可复用的小起点 |
| 统筹兼顾 | 平衡目标，明确侧重与底线 |

![总原则与三层九种方法](https://wechat2rss.bestblogs.dev/img-proxy/?k=951b34fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr4wACYZ7Sx9uEOjpPdjXlbhbjL0ASRMmK6aDiajX4FB40Dbpffedo1EhXdH1gzK7IzkRRMcb7VInfvgE2TyAYD7PNV9I7pibOtrM%2F640%3Ffrom%3Dappmsg)

总原则与三层九种方法

比如排查报错，可以先读代码和日志，形成假说，集中验证，再检查修复结果。组合工作流会规定每步交给下一步什么，避免只输出一串分析文字。

![复杂问题排查的一种方法组合](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4c20a20&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr53xDdV9aHEGny6YFZGbLLo8jM2PINwUjnvSWoqDsibg8rvenTzUwicXOclcMkY0dsWXOeaGLUVyOFOUqZMfQlhnZzY11grMHicbw%2F640%3Ffrom%3Dappmsg)

复杂问题排查的一种方法组合

### 怎么用，先从一个任务开始

有 Node.js 18.17及以上环境，可以运行安装器，选择宿主：

npx qiushi-skill

支持 Claude Code、Codex、Cursor 等宿主，但接入方式不同。Claude Code 可通过会话钩子加载入口，Codex 侧安装到技能目录。手动斜杠命令也要看宿主是否支持。

装好后，可以直接提出任务：“帮我排查这个报错，先列事实、推断和未知，再验证修复方案。”

### 有方法，也要看实际结果

入口会按场景选方法，明确的直接执行任务可以跳过下游技能。原著引用和详细指南按需查阅，不必每次全部加载。验证循环先设完成条件和轮数，超限就汇报。

这些规则影响的是 Agent 的工作过程，不能保证回答准确或自动消除错误。是否真正查证、通过测试，仍要检查输出。项目采用 MIT 许可。

### 参考链接

[1] HughYau/qiushi-skill　<https://github.com/HughYau/qiushi-skill>

本文由山行整理自：HughYau/qiushi-skill[1]，如果对您有帮助，请帮忙点赞、关注、收藏，谢谢～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=35979b33&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2NzkxNDY0Ng%3D%3D%26mid%3D2247491299%26idx%3D1%26sn%3D04370d9e62975230c6b794cb2e0aaa94)
