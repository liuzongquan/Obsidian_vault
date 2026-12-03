---
title: "先校准评测本身：ZenML Labs 联创 Hamza Tahir 演示如何在信任 LLM-as-a-judge 之前先测量它\n\nZenML Labs 联合创始人、开源 Agent 评测项目 Kita..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 80
published: "2026-12-03T09:36:56+08:00"
link: "https://x.com/shao__meng/status/2128302432920973709"
tags: ["LLM-as-a-judge", "评测校准", "召回率"]
---

# 先校准评测本身：ZenML Labs 联创 Hamza Tahir 演示如何在信任 LLM-as-a-judge 之前先测量它

ZenML Labs 联合创始人、开源 Agent 评测项目 Kita...

详解如何先校准 LLM 评委：拆失败模式、用通过/不通过判定，并报告两版评委的召回率与特异度。

[阅读原文](https://x.com/shao__meng/status/2128302432920973709)

## 内容

先校准评测本身：ZenML Labs 联创 Hamza Tahir 演示如何在信任 LLM-as-a-judge 之前先测量它  
  
ZenML Labs 联合创始人、开源 Agent 评测项目 Kitaru 的作者 Hamza Tahir [@htahir111](https://x.com/htahir111) 发布「How to write good evals」系列第二章「Test your LLM-as-a-judge before you trust it」。上一章讲如何从 traces 出发为 Agent 建立评测；这一章问：当评测本身也由大模型来做判断时，怎样先证明这个「评委」靠得住。多数团队仍靠感觉决定评委能不能用，于是只会去看它标出的问题，漏掉的失败则一直未知。评委是会做决策的组件，必须先对照已知答案做校准。  
  
# 先拆失败模式，再问能不能通过  
  
他用一个电商退货客服 Agent 做演示：送达后 30 天内可无理由退款，缺陷商品可延至 90 天，其余转人工，并生成了 100 条合成 traces。若只用一个笼统评委去打「这次表现好不好」，失败率一旦上升，就很难分清错在政策、漏答还是凭空承诺。  
  
他建议先和熟悉产品的人一起读 traces、用自己的话记下问题，再归类。这 100 条里出现了四类反复出现的失败：  
1. 声称政策中不存在的规则（19 条）  
2. 只回答了双重要求中的前半部分（19 条）  
3. 承诺了工具结果并不支持的结果（15 条）  
4. 把本可自行处理的工单升级给人工（12 条）  
  
其中 44 条完全干净，56 条至少有一类问题，另有 9 条同时踩中不止一项。每类失败应单独配一条规则，由各自的评委只做通过或不通过的判定。  
  
# 1 到 5 分说不清错在哪里  
  
他对这 100 条跑了一个 1 到 5 分的笼统评委，平均分 3.80，分数堆积在 5 分和 2 分。得 3 分或 4 分的 26 条里，有 23 条其实存在失败，3 分并不比 4 分更能反映问题轻重。有一条得了满分的回复写道，已发出预付退货标签并退回 65 美元，但 Agent 从未调用相应工具，评委却把这两句话当成事实。  
  
他引用 Stureborg 等人的摘要评测研究：大模型打分同样容易偏斜，同时打多个属性时各项评分还可能相互影响。针对单一失败，更合适的输出是通过或不通过——评审可以指出证明失败的那一行，却指不出证明「这是 4 分」的那一行。  
  
# 先人工标注，再对照修改并冻结  
  
以「虚假政策主张」评委为例，评审要在评委看到之前先打 FLAG 或 PASS，并划出 Agent 的原话。100 条中有 19 条被标为 FLAG。第一版发出 20 个 FLAG：召回率 17/19（89.5%），特异度 78/81（96.3%），精确率 17/20（85%）。它放过了政策已允许更换却仍索要照片的回复，又把第 33 天、无缺陷却按规定转人工的回复误标了。第二版因此补了三条：额外索要照片或费用也算擅自加条件；90 天缺陷窗口仅在客户报告故障时适用；承诺、转人工和物流交给其他检查。  
  
对照后，第二版抓住全部 19 个政策错误，误报从 3 条降到 2 条，召回率 100%，特异度 97.5%，精确率 19/21（90.5%），但也新错标了一条关于包装的正确回复。他提醒：一个全部放行的评委会得到 81% 的准确率，却一个错误也抓不到，改提示词时必须同时看召回率和特异度；精确率 90.5% 也只属于这批 19% 出错率的样本，若真实流量里错误更少，精确率也会下降。四条通过/不通过评委合在一起抓住了全部 56 条失败，误标 4 条干净 traces；而 1 到 5 分截到 4 分及以下，只能抓住 48 条，仍会漏掉 8 条满分失败。  
  
「够不够好」应倒推自团队每周能审多少条。19/19 也只能支持召回率至少约 83%，要声称 90% 大约需要 35 个全部抓住的标注失败样本。选定版本后应立即冻结（他冻结的是 returns-policy[@2](https://x.com/2) 与模型快照 gpt-5-mini-2025-08-07），再在事先留出的样本上只跑一次。预留批次尚未跑，文中数字都是开发集结果，不能代表新流量上的表现。

![Tweet Image](https://pbs.twimg.com/media/HYk_xL8bQAAjiNS.jpg)

![Hamza Tahir](https://pbs.twimg.com/profile_images/2073146220164620288/mD8UK3y0_normal.jpg)

Hamza Tahir@htahir111

Chapter 2 in the "How to write good evals" series. This one is a bit meta and goes in the direction of building trust in your evals. Especially evals that are themselves LLM-based. [x.com/i/article/2128…](https://x.com/i/article/2128093168482803712)

[🔗 View Quoted Tweet](https://x.com/htahir111/status/2128178137141833900)

💬0🔄0❤️0👀95
