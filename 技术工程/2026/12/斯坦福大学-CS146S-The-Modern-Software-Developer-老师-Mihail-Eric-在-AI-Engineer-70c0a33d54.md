---
title: "斯坦福大学 CS146S: The Modern Software Developer 老师 Mihail Eric 在 AI Engineer 谈垂直 GTM Harness\n\nCS146S: Th..."
source: "meng shao(@shao__meng)"
category: "技术工程"
score: 72
published: "2026-12-03T08:47:31+08:00"
link: "https://x.com/shao__meng/status/2128289996939661778"
tags: ["垂直 GTM", "Harness", "Agent 评测"]
---

# 斯坦福大学 CS146S: The Modern Software Developer 老师 Mihail Eric 在 AI Engineer 谈垂直 GTM Harness

CS146S: Th...

Mihail Eric 讲解 Monaco 的垂直销售 Agent 架构，含世界模型、记忆、MCP 与评测体系。

[阅读原文](https://x.com/shao__meng/status/2128289996939661778)

## 内容

斯坦福大学 CS146S: The Modern Software Developer 老师 Mihail Eric 在 AI Engineer 谈垂直 GTM Harness  
  
CS146S: The Modern Software Developer 课程解读  
[x.com/shao\_\_meng/sta…](https://x.com/shao__meng/status/2103318959349285119)  
Building World-Class GTM into an Agent — Mihail Eric, Monaco  
[youtube.com/watch?v=TI9MiZ…](https://www.youtube.com/watch?v=TI9MiZJnFSg)  
  
# 世界级 GTM 的四件事  
  
加入 Monaco 约两年来，他从内部销售团队里抽出四条原则：  
1. 知识：卖给哪些公司、找谁、对方在意什么。最好的销售对此往往近乎百科全书。  
2. 判断：用什么角度联系、对方真正关心什么，以及何时开口。人们很少想收到推销邮件，关键是碰到他们刚好想买的时刻。  
3. 流程：定义和搭建 TAM（目标市场），写出真正能约到会议的序列，把可复用的工作流固化下来。  
4. 适应：随着公司和买家的需求变化，动态调整策略。  
  
# 垂直 Harness 的几层积木  
  
他认为多数垂直 AI 系统自下而上都是同一组积木：领域数据与世界模型、Agent 工作区、记忆与持久化、由专家指导的工作流，再以评测贯穿始终。具体到销售，他们自建了约 3,000 万条公司记录、约 5 亿条人物记录，覆盖任职经历、头衔与公司—人关系，并配上随客户销售动作演进的动态数据补全。典型组织里可沉淀数千场会议转写，电子邮件有时可达数十万封。执行层是带短期文件系统的微虚拟机沙箱，产出写入长期存储；自定义 MCP 既查询内部世界模型，也能按客户需求接上特殊工单或文档系统。  
  
记忆分用户与组织两层，开通时分别写入邮件转写与偏好，以及业务背景、开通访谈与 ICP（理想客户画像）。他们还做了名为 reflections 的机制（也有人称为 dreaming 或 sleeping）：成交会议、关单等事件会触发 Agent 阅读上下文、写出候选学习，再定期排序写入主记忆，几乎每天演进。  
  
工作流有两种：意见鲜明的 Monaco Agent，把会议准备、销售辅导、管道复盘、需求生成等做成针对自身 Harness 优化的流程（他认为放到通用 Claude 里会更慢也更贵）；以及开放的 Agent 构建器，让客户自带工作流，例如寻找暖介绍并经 LinkedIn 提出请求，或在通话后给转写打分再经 Slack 回传辅导。评测覆盖销售全周期的 Agent 任务已超过 100 项，他们与 Braintrust、Judgment Labs 合作，强调 traces 就是新的石油，好坏标准由内部 GTM 专家来定——在垂直 AI 里，Agent 的对错始终取决于情境。  
  
# 再触达、相似客户，以及组织怎么接上  
  
两个案例都来自他现场给出的内部结果。再触达 Agent 针对曾经有望、后来失联的暖线索，回复率可达 30% 以上，大约是典型冷启动的 10 倍。相似客户（lookalike）Agent 根据刚成交的客户去找类似账号并做针对性触达（比如刚拿下 Uber，再去看 Lyft 或滴滴），回复率约 5.8%，对照完全冷外呼最好情形下的 2% 到 3%。他还口述了一个个案：有客户仅凭这类触达就拿下约 1,500 万美元的成交。  
  
他把成功归因于把专家和工程接到一起：双方共用 MCP、Slack 机器人以及 Skills，GTM 团队也可直接在 Braintrust 里查看 traces。公司从一开始就用自己的产品做销售，称作 Monaco for Monaco；最好的销售被嵌入产品组织，担任 Head of Agent Deployment，讨论新功能时与工程有同等投票权，并定期办 Agent 黑客松。问答中他补充，营销侧尚未全面用上同一套 Harness，预计未来数个季度扩展；工程按工作流分队，销售不必懂技术。被问及较高回复率时，他的回答是多渠道并行：邮件、冷电话和礼品营销要放在一起做。

![Tweet Image](https://pbs.twimg.com/media/HYk0dsZaYAEXjBB.jpg)

![Mihail Eric](https://pbs.twimg.com/profile_images/1470840933713207296/ncMAXAa2_normal.jpg)

Mihail Eric@mihail\_eric

I've spent the last two years obsessed with understanding world class sales and how to build it into an AI product. At the [@aiDotEngineer](https://x.com/aiDotEngineer) Code Summit, I shared the core pieces of our agent platform:  
  
𝗦𝗮𝗹𝗲𝘀-𝘀𝗽𝗲𝗰𝗶𝗳𝗶𝗰 𝘄𝗼𝗿𝗹𝗱 𝗱𝗮𝘁𝗮 𝘀𝘆𝘀𝘁𝗲𝗺. Monaco's data system holds about millions of company records and hundreds of millions of people records. Enrichment pipelines run continuously for each customer, so our platform is the dynamically evolving source of truth for their sales motion (ie who they're targeting, their ICP, ideal buyer). A typical org brings thousands of transcribed sales meetings and sometimes hundreds of thousands of emails.  
  
𝗥𝗲𝘀𝗶𝗹𝗶𝗲𝗻𝘁 𝗮𝗴𝗲𝗻𝘁 𝘄𝗼𝗿𝗸𝘀𝗽𝗮𝗰𝗲𝘀 𝘄𝗶𝘁𝗵 𝗱𝗮𝘁𝗮 𝗮𝗰𝗰𝗲𝘀𝘀 𝘁𝗼𝗼𝗹𝘀. Agents run in a sandbox with short-lived file systems on micro VMs, and their work is saved to long-term storage. An optimized custom MCP gives them access to our world model and to each customer's third-party tools.  
  
𝗦𝗲𝗹𝗳-𝗶𝗺𝗽𝗿𝗼𝘃𝗶𝗻𝗴 𝗺𝗲𝗺𝗼𝗿𝘆 𝗳𝗼𝗿 𝘂𝘀𝗲𝗿𝘀 𝗮𝗻𝗱 𝗼𝗿𝗴𝘀. Memory is seeded from onboarding calls, emails, and the customer's ICP definition. We call the update loop reflections. Events like a converted meeting or a closed deal produce candidate memories, which get ranked and promoted into the main memory.  
  
𝗘𝘅𝗽𝗲𝗿𝘁 𝘀𝗮𝗹𝗲𝘀 𝘄𝗼𝗿𝗸𝗳𝗹𝗼𝘄𝘀. Our opinionated Monaco agents handle things like meeting prep and pipeline reviews, and customers can build their own. As an example, the re-engagement agent gets 30%+ reply rates on warm leads that went cold.  
  
𝗗𝗼𝗺𝗮𝗶𝗻 𝗲𝘅𝗽𝗲𝗿𝘁-𝗱𝗲𝗳𝗶𝗻𝗲𝗱 𝗮𝗴𝗲𝗻𝘁 𝗲𝘃𝗮𝗹𝘀. In vertical AI there is no absolute correctness, only correctness informed by the experts in your domain. We trace 100+ agent tasks across the sales life cycle, and our go-to-market team defines what a good output looks like. They use the same MCP tools our agents do and can see the traces. Our best salesperson joined the product org because we believe the best sales product should be built by the best sales practitioners.

![Tweet Image](https://pbs.twimg.com/media/HYjJbbraYAAK5eh.jpg)

[🔗 View Quoted Tweet](https://x.com/mihail_eric/status/2128172512819433830)

💬0🔄0❤️1👀412📊1
