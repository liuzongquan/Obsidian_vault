---
title: "程序员的AI工具正在给工作添乱！Instagram掌门人反对追逐Token用量：别把工具使用量，当成生产力"
source: "51CTO技术栈"
category: "技术工程"
score: 80
published: "2026-11-20T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943797&idx=1&sn=a30725793986020af9b7da358837aca7"
tags: ["Adam Mosseri", "Token用量", "AI生产力"]
---

# 程序员的AI工具正在给工作添乱！Instagram掌门人反对追逐Token用量：别把工具使用量，当成生产力

Instagram负责人莫塞里在访谈中表示，不应把AI使用量、Token消耗当作生产力目标，而应看实际交付与产品改善。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943797&idx=1&sn=a30725793986020af9b7da358837aca7)

## 内容

原创 姜片 2026-11-20 18:00 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1fb79a78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgKcPuoibhPlUp7fajGLTju6BQTpzlZE0no17fz4RibkvkOCadKUFUuz0xR1jMmtqfOEgxJKgAb6U4VK0MNKxCKheuvJJwA3iciciaUc%2F0%3Fwx_fmt%3Djpeg)

莫塞里：我不会把AI使用量、Token消耗、代码行数，直接设成工作目标。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6a4647d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE0kIP9qbF1iaY7EoZpaic6IojvbXibd5ZGiatxmjtibQRcVbGAPM9Ijvp66yQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a98f6e11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FZhxqo7xEfgICbWXUepjsFwjTLJ6cHXt8o5yzNtAUR3WRZQuo3QXvfia5knMLHEXxKYqB73CfnxPE7LrJJfAeCpW3x2uDZWFuZQdy3ibbAJUBU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

编辑 | 姜篇

> 莫塞里：我不会把AI使用量、Token消耗、代码行数，直接设成工作目标。我关心的是最后做出了什么，产品是不是真的更有用。

> 莫塞里：我最初写了一篇很长的提示词，让AI帮我准备会议简报。结果只是多了一份要读的东西，对我毫无帮助。

> 莫塞里：AI写的邮件，如果我根本不会照着发出去，那它就没有真正替我省时间。

最近，来自Instagram负责人亚当·莫塞里接受《Silicon Valley Girl》的访谈。

他表示自己其实并不排斥AI，恰好相反：会议准备、邮件草稿、任务跟进，他都在试着交给自己搭的工具。

可当主持人问起怎样衡量AI生产力，他回答：一个工具能生成内容，和它能减少工作，中间还差不少事情。

这次他讲得具体：为什么AI生成的第一版简报没用，怎样让系统记住自己对邮件的修改，又怎样在换工具时保留这些积累。对开发者来说，这些做法比“多用AI”更值得拆开看看。

以下根据访谈视频翻译整理。

## **Token烧了多少，不能证明程序员干得多好**

主持人直接问他：你反对单纯追求Token用量，那你怎么知道AI到底有没有提高生产力？

Token可以理解为模型处理文字等内容时使用的计量单位。消耗越多，能看出调用规模。

> 莫塞里：我们会看谁用了最多Token。有时确实很有产出，有时却完全是在浪费钱。要分清这两种情况，但用量本身不是目标。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=20ee3f5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgJaKV3VO6ONibbehnpx93H3tRuCbdNqP9vfVhW5FT2guGFSZ6aicljKeELrmK2Xujffb8DgAnfaweJGj2XNWo6Ja9lYa7yjZ5lR0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*莫塞里谈Token消耗与生产力*

莫塞里认为，大公司容易把方便统计的数字，当成工作本来要达到的目标。他认为不能把使用记录全删除，而是把它们当作需要进一步观察的信号。

> 莫塞里：我会看AI使用、代码改动、代码行数这些数据，但最后关心的是实际影响：交付了多少东西，Instagram有没有更好用，用户的感受有没有改善。

对开发者工程团队来说，这个区别很明显：一个人把同一项任务来回返工，用量可能很高；另一个人交代清楚后很快完成，用量反而不多。仅用消耗排名，分不清谁真正解决了问题。

## **一篇长提示词，换来一份没用的简报**

莫塞里每天要看很多会议材料，有的几十页，有的上百页。他让Agent提前阅读，挑出最该留意的三四件事。

他仍然会读原文。简报的作用，是帮他带着重点去读，而不是替代全部阅读。

> 莫塞里：刚开始，我写了一篇很长的提示词，告诉模型怎样替我准备简报。结果很差，只是多了一份东西要读，对我一点帮助都没有。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49bc9e98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgL7BVchCSTibenaWTOBCs73E5lvpQ8UicKrJoibLwIuUZML82SyAW1ZNrkUOctXudHicn7mwiacC8k12UXA0W6QvhhC7u9I6g4CujyA%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*莫塞里回忆第一版会议简报的效果*

摘要可以写得通顺，却非常容易选错重点。模型眼里的重要信息，有可能并不是这次会议真正要做决定的地方。没有后续反馈，它也不知道自己错了。

莫塞里想表达的是让工具有机会看到结果：会前挑出的重点，到了会后究竟有没有被讨论？

## **邮件不像自己写的，就把改动给AI看**

邮件是他解释反馈机制时用的另一个例子。

AI先写草稿，放在草稿箱里。莫塞里检查、修改，再亲自发送。刚开始，草稿很潦草，读起来不像他写的，许多地方需要重写。

> 莫塞里：我让它保留自己写的草稿，再看我实际发出的邮件，比较两个版本，从差异里学习。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3a01d060&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgIlR94gW6cUyCicicJ3rMiblvTs4qYISLQWNuPlXC1W8Sia3a3A8dkKRsIfDmdteoECdARoyMYu6RmINmv2QXWYp6WN3jrwocLiakdk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*莫塞里介绍邮件草稿与最终发送版本的比较方式*

他的办法是，每天让系统回看这些修改，逐渐积累对语气、偏好和日程的了解。这样，他可以不用在每一封邮件之后重新解释自己不喜欢什么。

> 莫塞里：如果AI写得像另一个人，写出来的邮件我根本不会发，那它并没有节省我的时间。我也不想每次都手动重复反馈，所以才建立这套循环。

这里的“学习”，指系统持续利用修改记录改进后续输出。

对做AI应用的开发者，这里有一个容易遗漏的环节：用户改完输出之后，这次改动有没有被留下来、用于下一次工作？如果没有，用户今天纠正过的毛病，明天可能还得再纠正。

## **会前抓错了重点，就拿会后的结果纠正它**

会议简报也采用了类似做法，只是可供比较的不再是一封最终邮件。

会后，系统寻找产品经理发出的行动项、会议记录、莫塞里自己的笔记，以及相关沟通，再回头检查会前简报。

> 莫塞里：如果简报说这三件事最重要，结果会上根本没讨论，那就该回头看：我真正关心的是什么？团队的策略是什么？争议最大的决定在哪里？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d830fd1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgKY9hr1cpIczcVGZwhN98xVg1fs5EGlAj1dFVZPKBicEeToPWmS2bDme8Nykn3QxEVm90DNH5h1IAot7JZ8u2AyEg5pzZhwHh74%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*莫塞里谈会后材料怎样帮助检查会前简报*

按他的说法，经过一两个月，这份简报才从浪费时间的材料，变成真正有帮助的工具。

这不是让AI随口给自己打个高分。它得拿后续发生的事情作参照。原材料仍然要看，会议仍然是人去参加，但准备工作的好坏不再只看摘要写得漂亮不漂亮。

邮件有最终发送的版本，会议有会后的决定。两套工具能改进，靠的是拿到了这些后续信息。

## **管理者亲手搭工具，不是再造一排聊天框**

这些工具起初是分开的，后来被莫塞里放进一个统一的工作台，他叫它“Desk”。

会议、材料、待办事项、历史记录都在里面。名为Roger的部分，会帮他记住会议、邮件等场合里提过的要求，提醒哪些承诺还没有收到结果。

> 莫塞里：这基本就是我一直在脑子里想象的工作桌面。以前只能在脑子里排，现在能真正把它做出来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2493c3d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgIGmSMvoyIUrEdoF5bqczXTWtcS0ImD9x2Ovib9ozQ8t2gdJo7cHoDhyjyt4JC6ic5EYMQwySrUZMezCe19xibSn4OxxgHRWRTSPE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*莫塞里介绍自己的Desk工作台*

他介绍，这套系统用了公司的内部工具和接口，以及一个Web应用和数据库，夜间任务持续整理会议与消息。它并不是普通用户只输入一句话，就能得到一个现成产品。

主持人问，所有人都得自己做这么一套吗？他的回答是否定的。待办没那么多，只让助手提醒重要邮件是否超时未回复，也可以有用。

> 莫塞里：你不需要为每件事都做一个应用。有时我只是要在见一个人之前获得背景信息，一条消息就够了。

工具也没有让他准备包办所有决定。谈到团队管理，他反而强调，应该让更靠近具体工作、也更有资格的人做决定，并明确谁负责，避免所有事情都等自己点头。

在他的实践里，搭工具是为了少忘事、少整理、少阻塞同事，不是把每个决定都收回自己手里。

## **换一个模型，需要把他的记忆也提出来**

莫塞里还展示了一套共享记忆系统Custodian，主要用来缓解频繁更换个人工具的麻烦。工作环境另有系统，并非个人和公司材料全混在一起。

> 莫塞里：不停换工具时，每次都重新教它认识你，很烦。所以我让不同工具接入同一套记忆，让它们能利用彼此积累的信息。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0777d22e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgKsTxRBbrGibZ6S9UCXdcdJNCDQwqPT6PTGp0ur50h3ndw7CWQPXUrfmQtiao6IYSv1GjkqOzOolluwzT0dbuMBhn6jwwIIibQicPs%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*莫塞里介绍独立于单个聊天工具的共享记忆*

按他的介绍，记忆以文本文件保存，还可以按含义查找。例如“怎样写一封像我写的邮件”，不必只留在某一次对话里。不同工具按规则读写这些内容，新工具来了，也能接着用。

这里能看清的是一个设计选择：模型和工具可以换，已经积累的使用偏好尽量不要跟着清零。

这也解释了，为什么一套合用的AI工具不只取决于模型本身。用户怎样修改、结果是否有用、哪些信息值得保留，都需要应用把它们组织起来。

## **写在最后**

莫塞里没有把自己搭的系统说成一次就成功的作品。第一份简报没用，邮件也不像他；改变发生在他把修改和后续结果交回系统之后。

所以，看一个AI工具有没有帮上忙，可以问得更直接：原来需要重写的邮件，现在还要改多少？原来容易忘掉的事，现在能否及时找到？会前材料有没有帮助人看准重点？

如果这些没有改善，工具生成得再勤快，也可能只是在给人增加下一份工作。

参考链接：

<https://www.youtube.com/watch?v=CN8c1edTCew>

`——好文链接——

开发者不应该只学AI！谷歌前高管：别只盯着Vibe Coding，机会藏在旧产品里

IDE还没到退场的时候！纳德拉谈AI冲击：模型能力一跃升，开发工具就得跟着变

用了AI就是“低端开发”？Syntax两位开发者：Vibe Coding成了骂人的话，认真做工程的人也被误伤了

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5d52b63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgJo8IcibL07wriaiaN0t4iaYt405QJQd52S3ibRhia2KIgKORYE0Fibf2smpbtn7vlCWnC9qiaXkOggBurrHtVqM78x2BBrQpCP5bO3UyQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a648489b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE08WAbJJdTMja6PvLXj2wheGNzev6OjG8Csq3SHErQQICIXKiatydK3xw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)`

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=bd372b17&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODI5Njc2MA%3D%3D%26mid%3D2655943797%26idx%3D1%26sn%3Da30725793986020af9b7da358837aca7)
