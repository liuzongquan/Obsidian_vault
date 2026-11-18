---
title: "Auto-translated posts on X are such gems. I would've missed a post like this before, but now I get t..."
source: "Akshay Kothari(@akothari)"
category: "综合"
score: 66
published: "2026-11-18T10:02:57+08:00"
link: "https://x.com/akothari/status/2122873160962093448"
tags: ["Notion", "Agent记忆", "MCP"]
---

# Auto-translated posts on X are such gems. I would've missed a post like this before, but now I get t...

Notion 联创转发用户长文，论述 Notion 作为 Agent 上下文与记忆层的优势。

[阅读原文](https://x.com/akothari/status/2122873160962093448)

## 内容

Auto-translated posts on X are such gems. I would've missed a post like this before, but now I get to discover and hear from Notion communities around the world, right here on my timeline.

![Jeffrey.W](https://pbs.twimg.com/profile_images/1339415034493956096/iAQCFTOk_normal.jpg)

Jeffrey.W@JeffreyCalm

很多人似乎很难理解，为什么我，以及很多用之前用 Notion 的人，到目前为止 Notion 如此作妖都离不开 Notion。  
这条帖子我会稍微多讲一点，Notion 为什么是当下所有 Agent 最好的上下文伴侣，远超 Google Drive、Obsidian 这些。  
先说大家都知道的 Notion 是个直接对终端用户的产品， 因此它有一个完善的应用层。也就是，它的界面体验还不错。虽然很多人觉得 Notion 现在已经非常臃肿了，但你用过任何一款 Notion 的替代品就会发现，他们都在做 Notion 的子集。一旦深度使用，你就会发现他们缺乏某些 Notion 有但它没有的功能。 Notion 和当年的 Office 有点像——里面的每个按钮都对应着可能 5%-10% 的用户在用，没有任何功能是多余的， 区别只是你是否用得到。  
然后，Notion 真正强大的是数据层。  
其实早在 Notion 今年官方推出跨 Agent 记忆层之前，我就已经在用 Notion 做跨 Agent 记忆层了。  
我在 Notion 里建了一个数据库，并设置了合理的增删改查规则， 然后把它连到我的 Codex、Workbuddy、Herme、DSH 以及任何支持 MCP 的 Agent 上，实现了跨 Agent 的记忆大一统。  
我为什么用 Notion 做跨 Agent 记忆层，这就要说到我说 Notion 好用的第二点：  
很少有人意识到，Notion 在数据层上其实是三层镜像——块结构、Markdown 文档和向量数据库， 并且三层镜像是秒级同步的。  
当你接入 Notion 的 MCP 或做 Notion 的 API 开发的时候，会发现 Notion 可以对一个数据库进行字段筛选，可以进行关键词匹配搜索，还可以进行模糊搜索（实际是由 Notion 搜索 API 完成的向量搜索）。  
取回数据的时候，可以精确的按字段取回，按块取回，还可以取回整个 Markdown 文件。  
它几乎可以满足 Agent 对数据检索、存放和写入的所有需求。唯一的问题就是 API 并发不高，不能真的当对外的 App 的数据库来用，但对个人使用来说绰绰有余，绝对碰不到限速。  
你要使用开源框架在自己的环境里实现这一点， 光是性能消耗就不小，更别提三个版本数据之间的冲突管理。  
而更秒的是，其他类似的开源方案，都不会在提供如此复杂的底层数据逻辑的前提下，还给你一个可以直观手工修改的界面，而 Notion 天然就有这个界面，你打开 Notion App 就行了。  
再有一个，不各有所需，但我很看重的偏好——它是云原生。  
很多人会觉得数据在自己手里更踏实，但说实话，在现在互联网安全问题越来越严重的情况下，我对自己运维水平是越来越不信任的。  
比起折腾一个自己的上下文库， 把它放到公网服务器上还要折腾 ZeroTier 和 Tailscale。  
我更愿意相信大公司的运维能力，哪怕 Notion 刚刚因为上游 AI 供应商泄密了一波聊天记录，但我会觉得：Ok，这是几亿人的问题，总比我自建的工具被当肉鸡很久都不知道要好。  
因此，Notion 就是目前为止最好的 AI 上下文产品。  
注意，不是 AI 产品，是 AI 上下文产品。  
Notion 刚开始做 AI 的时候，好像多少有点 All in One 的惯性，希望把用户使用 AI 的行为留在 Notion 内部。在经历了过去一年的尝试之后，发现这个模式最后会变成给模型公司打工，索性大幅收窄了 Notion AI 的额度，但同时也做出了一些改变。 比如 Notion AI 现在可以使用 ChatGPT 的订阅额度来驱动了，再比如 ChatGPT、Claude 用户可以直接在应用内打开一个侧栏来在不切换界面的情况下以 Notion 作为上下文交互界面。  
这都大幅提升了 Notion 作为 AI 上下文应用的可用性。毕竟如果你真的对比过 ChatGPT 自己的空间和 Notion 就会发现，ChatGPT 的那个空间几乎根本是不可用的。  
所以，Notion 到目前为止的价值是什么呢，已经不再是 Notion AI 了。 而是一站式的上下文管理工具。  
而如果舍弃 Notion AI，仅将 Notion 作为 ChatGPT 或 Claude 的上下文托管端，Notion 的价格是 10 美元每个月。  
我觉得这个价格是非常公道且合理的。  
很多 Agent 记忆层的商业托管套餐都是 10 美元起步了，更何况 Notion 不是一个纯粹的记忆层，而是一套完整的，带用户界面的上下文管理方案。

![Tweet Image](https://pbs.twimg.com/media/HXOOrK6bQAA_H0Z.jpg)

[🔗 View Quoted Tweet](https://x.com/JeffreyCalm/status/2122196746638139793)

💬0🔄0❤️3👀255
