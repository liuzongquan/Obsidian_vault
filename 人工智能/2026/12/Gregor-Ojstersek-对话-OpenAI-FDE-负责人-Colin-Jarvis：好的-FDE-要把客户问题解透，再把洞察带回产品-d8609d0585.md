---
title: "Gregor Ojstersek 对话 OpenAI FDE 负责人 Colin Jarvis：好的 FDE 要把客户问题解透，再把洞察带回产品与研发\n\n@lennysan 在「State of th..."
source: "meng shao(@shao__meng)"
category: "人工智能"
score: 76
published: "2026-12-06T14:06:23+08:00"
link: "https://x.com/shao__meng/status/2129457406929518593"
tags: ["OpenAI FDE", "Colin Jarvis", "Deployment Company"]
---

# Gregor Ojstersek 对话 OpenAI FDE 负责人 Colin Jarvis：好的 FDE 要把客户问题解透，再把洞察带回产品与研发

@lennysan 在「State of th...

整理OpenAI全球FDE负责人访谈：FDE团队从2人扩至约140人，另设约200人的Deployment Company承接落地。

[阅读原文](https://x.com/shao__meng/status/2129457406929518593)

## 内容

Gregor Ojstersek 对话 OpenAI FDE 负责人 Colin Jarvis：好的 FDE 要把客户问题解透，再把洞察带回产品与研发  
  
[@lennysan](https://x.com/lennysan) 在「State of the tech job market: late 2026」里写到，FDE 在招岗位过去一年增长了 4.6 倍，目前大约 1500 个；此前全球往往只有几十个，而且大多在 Palantir。他也提醒，增长里既有需求变热，也可能混进了销售工程师等岗位改名。Gregor Ojstersek 因此把他与 OpenAI 全球 FDE 负责人 [@colintjarvis](https://x.com/colintjarvis) 对谈后整理的文章分享出来。  
  
# 内部 FDE 与 Deployment Company 如何分工  
  
对谈前一年，OpenAI 的 FDE 组织从 2 人起步，到对谈时大约 140 人。它夹在 GTM 与产品和研发之间，扮演「连接」：从客户处收集洞察和使用场景，再带回去改进产品和模型。许多问题后来会反复出现，于是另设了仍属 OpenAI、但是独立实体的 OpenAI Deployment Company，到对谈时大约 200 人，用来帮助客户用上产品、把问题真正解决掉。内部 FDE 打算保持相对精简，专注为产品和研发带回洞察；需要扩的是 Deployment Company。  
  
# 这个角色每天在做什么  
  
Colin 的定义是：FDE 要盯结果，去解决那些「问题解决之后的影响，会远大于工作本身」的问题。写代码是手段，真正要做成的是把问题解掉，最好做到自己不再被需要；同一问题若还要把他们请回来，通常说明还没有彻底解决。他们要扎实的软件工程师，也要善于沟通，能挖到真正的问题并把方案讲清楚。最好还具备客户所在行业的经验，但也要把领域专家和没有该背景的人搭配起来，因为跨领域过来的人往往更愿意挑战既有做法。  
  
日常是工程和客户侧来回切换。Colin 举了当时在日本推进的代码现代化项目：客户有大量遗留系统，单迁一套就可能花费数亿美元，他们用 AI 协助迁移。FDE 可能一整天都在和支付团队沟通，弄清迁造成功必须保住什么，第二天据此写测试，再过一天也许是在写迁移代码，或做展示进度的界面。反馈给产品和研发时要尽量具体，例如：「模型在这类 COBOL 到 Java 的任务上会卡住，我们需要更多这类训练数据。」既要让眼前的客户做成，也要让模型对后续客户变得更好。  
  
新人一般会被告知大约 50% 的时间在客户现场，不过会随项目变化：阿联酋和日本大约 80% 在现场，欧洲或美国可能每月有 2 到 3 周跟客户在一起。他们宁愿要 2 到 3 个有冲击力的现场日，也不要 4 到 5 个较平的日子。  
  
# 招人、入职，以及怎样算做得好  
  
招聘大致分三步：  
  
1. 招聘人员的介绍通话。了解背景，以及是否有希望投入的 FDE 方向。  
  
2. 与 FDE 经理或技术负责人做更细的面试。看经验和心态是否对得上。  
  
3. 现场面试，通常大约 4 场。包括偏解题的技术系统设计、针对曾解决过的问题做技术深挖，以及称为「拆解面试」的角色扮演：面试官先扮同事，再改扮客户，候选人要把方案讲清楚。这对从传统软件工程转过来的人可能不舒服，因为必须很快判断什么最重要并排好优先级。此外还有价值观与文化匹配，以及招聘经理的终面。  
  
入职很快。他们要能自己上手、偏创业公司心态的人，原先有 90 天安排，现在多数人 2 到 3 周就可以对接客户：第一周了解团队并见到技术负责人等同事，第二周就可以到客户那里边干边学。团队每 6 周办一次 FDE 训练营，把近期客户项目的经验做成培训，早期包括用 Codex 搭建和动手解决类似客户的问题；这也已扩展到 OpenAI Deployment Company。  
  
最容易做成事的 FDE 会选一个重要问题并把它解透：交给客户还不够，还要真正解决好、证明投资回报，并尽量做出评测，看方案会不会随着新模型继续变好。例如客户需要用 AI 编辑 PPT，模型当时做得不好，团队做了基准测试，并尝试把 PPT 表示成代码，后来找到更便于配置的方法，研发据此开始训练模型。其中一部分工作，后来成为通向 ChatGPT for PowerPoint 的因素之一。  
  
# 软件工程师可以怎样准备  
  
Colin 的建议是：先用 AI 去解决实际问题。可以选一个实用基准，比如客服场景，试着把它做高，并追问手里有哪些抓手、系统在哪里失败、改什么会更好。先把宽问题划出边界，做出第一版，建立评测，再专注改进。这既是角色的核心，也是准备面试的方法：技术深挖和系统设计里，考的往往就是这些能力。

![Tweet Image](https://pbs.twimg.com/media/HY1aMtuacAA1zk_.jpg)

![Gregor Ojstersek](https://pbs.twimg.com/profile_images/1807719960409681920/stv7djzz_normal.jpg)

Gregor Ojstersek@gregorojstersek

The Forward Deployed Engineer (FDE) role is booming right now!  
  
Therefore, I made the article: Inside OpenAI’s Forward Deployed Engineer Role available to everyone.  
  
The article is based on my conversation with [@colintjarvis](https://x.com/colintjarvis), Global Head of Forward Deployed Engineering at OpenAI.  
  
We talked all about what makes a great FDE, how they work with customers, and how engineers can prepare for the role.  
  
If you're preparing for a FDE role, this is a must-read article.  
  
Read it here: [newsletter.eng-leadership.com/p/inside-opena…](https://newsletter.eng-leadership.com/p/inside-openais-forward-deployed-engineer)

![Tweet Image](https://pbs.twimg.com/media/HYx3_RfWoAADR4z.jpg)

[🔗 View Quoted Tweet](https://x.com/gregorojstersek/status/2129208930018447496)

💬5🔄0❤️6👀583📊6
