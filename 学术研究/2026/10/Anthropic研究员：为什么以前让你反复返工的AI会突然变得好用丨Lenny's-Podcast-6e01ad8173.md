---
title: "Anthropic研究员：为什么以前让你反复返工的AI会突然变得好用丨Lenny's Podcast"
source: "晚点再听LaterCast"
category: "学术研究"
score: 82
published: "2026-10-19T22:35:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247489271&idx=1&sn=f9e8e3ef0d80e63bf5c0e2cd3d047d27"
tags: ["Emmanuel Ameisen", "可解释性", "Claude"]
---

# Anthropic研究员：为什么以前让你反复返工的AI会突然变得好用丨Lenny's Podcast

Anthropic研究员访谈：模型可靠性阈值决定何时值得交给AI，以及内部计算过程的解释路径。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247489271&idx=1&sn=f9e8e3ef0d80e63bf5c0e2cd3d047d27)

## 内容

原创 Capihom 2026-10-19 22:35 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e30d19f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUNwPtic6UWKZxiccNr50IJAH6V7zK2pqiaHyZquDDNnibwnT38Gh5mcvictdQaWKNDQNW0tUnmlJuMkAvyy9UuPCoTETD6DlVELa044ytmahxHHA%2F0%3Fwx_fmt%3Djpeg)

AI从需要反复返工变成能接手工作，变化发生在哪里？Anthropic研究员Emmanuel Ameisen用自己的代码工作、押韵实验和一道反复改错的数学题，解释模型的能力与可靠性，以及为什么不能只凭它给出的解释判断结果。

每天挑选一期硅谷AI科技值得关注的播客，让你与前沿同频。如果你现在没空可以收藏进 晚点再听LaterCast，在通勤、走路或做家务时一篇篇轻松听完

"我花了几年才熟练掌握SQL，后来让Claude学，它却比我还擅长。"

"不同任务有不同的可靠性门槛；模型持续进步，到某个时候，就可靠到足以派上用场了。"

"模型知道正确答案是12，但它又被训练成要说36，因为那是能得到奖励的答案。"

Emmanuel Ameisen花了几年才熟练掌握数据库查询语言SQL，后来在Anthropic的一个小项目里让Claude学习它，结果模型在这方面超过了他。

在这期Lenny’s Podcast里，这位Anthropic可解释性研究员讲了自己怎样一步步把大部分代码交给Claude，也讲了模型已经会解题、却仍然答错的原因。两段经历指向同一个日常问题：AI已经能做这件事了，什么时候才值得交给它？

## 从只找它讨论，到把大部分代码交出去

Emmanuel最初只在写代码卡住时找模型讨论，等它能稳定写出小段代码，才开始把这些片段交出去，后来能交给它的代码越来越长，到了今年，Claude已经承担了他大部分代码编写工作。

他记得Opus 4.5以前，自己还得紧盯着Claude，不敢让它独立写太多代码，到了4.5以后才敢多放手一些。在使用者看来，工具像是突然变好用了，但模型在训练中的进步可能一直很平稳，只是之前还没有好到足以改变他的工作方式。

他用写邮件举例：一个工具偶尔能写出好邮件，却经常需要大改，就很难真正替你省事；等到多数时候都能用，只需偶尔修改，你才愿意每天打开它。

"如果有一半的情况都要我进去修改，使用它反而在浪费我的时间；如果只需要修改一成，或者半成，那就更有用了。"

邮件里一句话不合适，自己改一改可能就能用，代码出了问题，却可能留下很长的排查过程，所以不同任务要好用起来，需要达到的可靠程度也不同。

## 补出一句答案，内部可能已经算了好几步

Emmanuel觉得，“预测下一个词”容易让人想到手机输入法，却低估了任务本身的难度：补出一个常用词，和在推理小说结尾补出凶手的名字，需要处理的信息完全不同，后者可能得先读懂整本书。

训练模型时，人们先搭起计算结构，再让它接触大量数据、反复预测后续文字，通过调整参数减少错误，之后还会进一步训练它按要求回答问题。训练方法和目标是人设计的，但它具体学会了哪些解题办法，并不是工程师事先逐条写进去的。

"把模型训练出来，并不等于理解它怎样工作。"

因此，他所在团队的工作是回头研究这些已经形成的能力。比如问Claude“达拉斯所在州的首府是哪座城市”，它会回答奥斯汀，但仅凭答案，无法判断它记住了这道问答，还是联系了几条知识。

研究人员查看内部计算，观察到与“得克萨斯州”和“首府”有关的中间活动，它们共同影响了答案。这与人先确认达拉斯在哪个州，再想起该州首府的解题办法相似，说明屏幕上只出现一个地名，内部也可能已经做过几步计算。

这些中间结果是一串串数值，并不是藏起来的中文或英文草稿。研究人员让模型处理大量不同的文本，记录哪些数值变化经常与某个概念一起出现，再主动改变部分内部活动，检查后面的答案是否随之变化，以此检验先前的判断。

![Emmanuel 向 Lenny 介绍，他的工作是研究模型内部怎样形成答案。](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7dc9ff1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUNwPtic6UWKYVCNiaFiaj4mpSZAzOHC8GYwcd3EHjiaMDEYdLjIVVF6q1UeJxiaTlneaBX6PHArs1tfEIAfria5EjYID36uYibLRVGXX2YQBkY07z4%2F640%3Ffrom%3Dappmsg)

Emmanuel 向 Lenny 介绍，他的工作是研究模型内部怎样形成答案。

## 下一行还没开始，它已在准备最后一个词

写押韵诗让这种内部安排更容易观察：如果只顾前面通顺，直到句尾才发现接不上韵，就得回头调整；要顺着往下写，最好提前知道整行最后准备落在哪个词上。

团队在Claude 3.5 Haiku上做过一组实验，诗的前一行谈到胡萝卜，结尾是grab it（抓住它），下一行可以用读音相近的rabbit（兔子）收尾，既能押韵，也能接上胡萝卜的意思。

他们发现，下一行还没开始写，模型内部就已经出现了与rabbit等候选词有关的活动，随后生成文字时，可以利用这些信息安排前面的词，让整行最终落到合适的结尾。

为了检验这一点，研究人员削弱了与rabbit有关的内部活动，模型便调整整行的写法，改用同样能押韵的habit（习惯）收尾，前面的文字也随之改变。这组干预实验见团队的公开研究介绍。

"我们找到的计划存在于模型的中间计算结果里，模型甚至不必把它说出来。"

逐个输出文字，与提前安排后文并不矛盾。模型仍然在预测下一个token，也就是一个词、词的一部分或其他文字片段，但预测当前片段时，内部可能已经包含了后面要写什么的信息，就像人逐字说话，开口时也可能知道整句话准备说到哪里。

![Emmanuel 讲述写诗实验，模型内部的安排会影响后面生成的词。](https://wechat2rss.bestblogs.dev/img-proxy/?k=410574c4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUNwPtic6UWKYP4TqvPczmbqaZ1TYUhWxYM5Gp3XHiatzSKdxhefFt4ohe1r5tRbYTFIlqibszeoWC7klmz2mh17dDqPWlgkNOYhk8pgDMiaSqpA%2F640%3Ffrom%3Dappmsg)

Emmanuel 讲述写诗实验，模型内部的安排会影响后面生成的词。

## 它算出了12，却坚持把答案改成36

内部计算也帮助团队查清过一种奇怪的错误。Emmanuel回忆，一个训练中的模型有时做数学题会先算出12，接着否定自己，说答案应该是36，重新计算仍然得到12，却又把答案改成36。

他在节目里转述了模型当时的改口：

"不，答案肯定是36，我应该说36。"

模型后来甚至用全大写写出“我被恶魔附身了”，反复否定自己的计算结果。研究人员往内部查，才发现它还在处理题目、尚未开始解题时，与36有关的活动就已经很强。

再查看训练数据，问题逐渐清楚了：类似题目的答案曾被意外标错成36，模型虽然有能力算出12，却也记住了曾经被奖励过的错误答案，所以重新计算会得到正确结果，训练留下的影响又把输出拉回36。

在这个案例里，正确结果早已出现，再让它重复计算，未必能消除错误训练信号的影响；输出中那些检查和改口的文字，反而需要借助内部计算和训练数据才能解释。

## 交给它之后，还要知道怎样检查结果

可解释性研究本身也还不完善。团队在2025年论文中说明，目前的方法只能捕捉部分计算，工具还可能带来偏差，即使找到了一些有意义的线索，也远没有完全读懂整个模型。

"我发现，越往模型内部看，就越不确定它们究竟怎样工作。"

Emmanuel谈到安全措施时，提到了一些不必等内部研究完成就能做的事：根据使用情景限制联网权限，或者只允许模型访问电脑上的一小部分内容，也可以监测聊天记录，检查有没有不当行为。这些办法与内部研究一起使用，分别处理能观察和控制的问题。

放到日常工作里，我们也可以把检查放在实际产出上。写代码就运行和测试，整理资料就回到原始来源查证；如果模型声称完成了一项操作，就对照结果确认它确实做到了。它给出的解释可以帮助排查，但不能替代这些核对。

是否值得多交一些工作，还得把自己的修改算进去：结果大体可用，但每次都要花很久找错，就未必比自己做省事；如果多数结果能用，剩下的错误也容易发现和修正，才更有理由扩大使用范围。

## 写在最后

如果你曾因为返工太多放弃某种AI用法，可以拿一项熟悉、容易检查的任务重新试试，把核对和修改的时间也算进去，再决定要不要交给它。先交出结果容易检查的一部分，留意它反复出错的地方，再根据实际表现扩大范围，比一次把整件工作交出去更容易判断问题出在哪里。

内容来源："A mind-expanding conversation on how models actually work | Emmanuel Ameisen (Anthropic)"丨Lenny's Podcast

原视频：<https://www.youtube.com/watch?v=JHo-aiePjoM>

相关文章

* [《编程正在消失，但软件机会才刚刚开始》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247485157&idx=1&sn=b5b634899da3edfbe4bf8f0752211036&chksm=f51d3e1ac26ab70cd5a9def128c150af19166356b030c83a83d7ee01da8dd7f554fc64f563b5&scene=21#wechat_redirect)
* [《The Next Wave｜AI Agents 会替代我们吗？》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247484561&idx=1&sn=8cb40b9c0c77bb8b9457d5434b1d7635&chksm=f51d3c6ec26ab578520a55af928f97a33d8b189e39d10359a0db2dfb1447d7afc2e5f767dc9c&scene=21#wechat_redirect)
* [《Latent Space Podcast | OpenAI ChatGPT Agent 首发全纪录》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247484559&idx=1&sn=0e0a030e713acf12e199c50a3a7662dc&chksm=f51d3c70c26ab566fc685035996a89255c156eea20013b866e433abd011bcd49af775bcad685&scene=21#wechat_redirect)

如果你现在没空，可以收藏进晚点再听，通勤、走路或做家务时一次性听完⇣

⇣ 关注我，每天为你更新硅谷最新的 AI 创业／科技播客总结，让你与前沿保持同频 ⇣

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=574d5206&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzcxMDA5NTI0OA%3D%3D%26mid%3D2247489271%26idx%3D1%26sn%3Df9e8e3ef0d80e63bf5c0e2cd3d047d27)
