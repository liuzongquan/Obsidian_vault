---
title: "用了AI就是“低端开发”？Syntax两位开发者：Vibe Coding成了骂人的话，认真做工程的人也被误伤了"
source: "51CTO技术栈"
category: "技术工程"
score: 72
published: "2026-11-17T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943765&idx=1&sn=a97ccf0d7aadad4b2b95c15fc19d272e"
tags: ["Vibe Coding", "Syntax", "AI辅助工程"]
---

# 用了AI就是“低端开发”？Syntax两位开发者：Vibe Coding成了骂人的话，认真做工程的人也被误伤了

Syntax两位开发者谈AI写代码时代仍由人做工程决策，驳斥Vibe Coding被污名化。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943765&idx=1&sn=a97ccf0d7aadad4b2b95c15fc19d272e)

## 内容

原创 姜篇 2026-11-17 18:00 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69e3a96b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgI5MicbI9xO1v4OYuicgTb09TrTHEOFiabkrw95nxa8p3J76ZfgSkd0Dr8AN1sRCic99YArrMePNGcJib2Zx2BibiaPoicwAfQy72iazGKQ%2F0%3Fwx_fmt%3Djpeg)

CJ·雷诺兹：最近我用AI写了几乎所有代码，但决定仍是我做的。我安排它怎么干，也仍然是在做工程。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6a4647d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE0kIP9qbF1iaY7EoZpaic6IojvbXibd5ZGiatxmjtibQRcVbGAPM9Ijvp66yQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=590a7d5c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FZhxqo7xEfgJHFHFZQzXXfOxzPSfWl68iar5ibddZJERiah5p3dJBDSXLiaTAhKVfD23msPQ2409MSmfic2RXKUetju7iaKOQQgnMvWhiadHY7lSAGY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

编辑 | 姜篇

> CJ·雷诺兹：最近我用AI写了几乎所有代码，但决定仍是我做的。我安排它怎么干，也仍然是在做工程。

> 斯科特·托林斯基：不能因为一个项目用了AI，就把它整个扔掉。但那些未经修改、缺少判断的成品，确实一眼能看出来。

> CJ·雷诺兹：代码库越清楚，AI越容易在里面工作。把所有决定都交给模型，并不会让工程问题消失。

这几句话出自AI Engineer CODE Summit 2026的一场对谈。对话的是Syntax的两位开发者成员：斯科特·托林斯基和CJ·雷诺兹。

**备注：斯科特·托林斯基（Scott Tolinski）开发者播客Syntax的联合主持人，也是编程教学平台Level Up Tutorials的创办者。**

**CJ·雷诺兹（CJ Reynolds）：Syntax的资深内容创作者，同时主持开发者节目Coding Garden。**

他们一开始聊的是一个给Agent用的提示词，后来谈到代码结构、开发者技能，最后被现场观众问起了“Vibe Coding”这个词。

问题来了：**当代码几乎都由AI生成，开发者还能决定它该怎么写、哪里不能改，以及什么结果可以交付吗？**

下面按原视频翻译整理。

## **AI写了所有代码，他为什么还说自己在做工程**

现场有观众问，到了2026年，“Vibe Coding”究竟是什么意思？这个词现在常被当成一句贬损：只要项目里用了AI，就有人认定它是随手写出来的。

CJ的回答有点拧巴，却很像开发者今天的真实处境。他起初也把Vibe Coding理解成“不关心代码，只管最后看起来像不像”。但他自己现在做项目，代码几乎全由AI来写。

> CJ·雷诺兹：AI在写所有代码，可决定仍是我做的。我在安排整个过程，也仍然在做工程。我更愿意把自己做的事叫作“AI辅助工程”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d37d928&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgKZXa7CvAwdibagz4mCoTYqIEGm2h0iadQfOZAEatgKNwuHrFevlKF7Q0rNnokOP7mpdrwUqSib4JlXfRGRzqujL0Jljhn4jj9yeY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*CJ谈“AI写代码，但决定仍由我做”*

他所说的“决定”，不是按下生成按钮以后挑一版顺眼的结果。

前面聊到自己的CLI工具时，他已经举了例子：文件读写原本散落在代码库的十来个地方，他决定把它们收进同一个文件管理模块，再用Lint规则禁止直接读写文件。AI写后续代码，也得走这条路。

这也是他不愿给自己的工作贴上Vibe Coding标签的原因。AI负责实现，**人仍然在决定系统该遵守什么约定**。

## **“Vibe Coding”怎么成了一句骂人的话**

CJ并不否认，有人真的会把AI输出原样扔进项目里。他反感的是另一个极端：看到“AI参与”四个字，就断定作品没有经过工程处理。

> CJ·雷诺兹：我确实看到“Vibe Coding”被当作贬义词使用。有人贴出自己的应用，马上就有人说“这是Vibe Code出来的”，然后不再认真看它。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c60d4847&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgLYUxSfbMLN7vhAKycqAGa4ktCvZcOL8lNw4t3aVBicFibZicQicQnWq7iaVnjsSgDkSSJkjaZ0DyWqzOf3nUpWiavUFQW3nXmqfnQSY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*CJ谈“Vibe Coding”被当作贬义词*

斯科特接过这个问题。他不理解为什么“用了AI”本身就足以否定一个项目；但他也承认，某些作品会明显暴露出没人继续编辑、没人检查细节、也没人对最后效果负责。

> 斯科特·托林斯基：我不赞成只因为用了AI，就把所有东西一概扔掉。可有些成品确实透着缺少打磨、缺少品味，也缺少对结果的掌控；这才是让人立刻失去兴趣的地方。

这段争论里，两人并没有给Vibe Coding定一条统一的词典释义。他们的意思是：**评价一个项目，要看开发过程有没有人做判断，成品有没有人检查，而不是只查它有没有用AI。**

## **想让Agent少走歪路，先把代码库理顺**

对谈开头，他们聊到一个提示词：“找出应用里所有隐含的状态机。”这话听着玄，其实是前端代码里很常见的问题。

一个页面可能分别用isLoading、hasError、isSuccess几个开关表示状态。开关一多，“正在加载”和“已经报错”就可能同时为真，界面该显示什么，全靠散在各处的判断勉强支撑。把状态明确写成“加载中、成功、失败”，再规定状态之间怎样切换，开发者和Agent都更容易知道哪些情况不该出现。

> 斯科特·托林斯基：这些布尔状态可能把界面带进不可能的状态。把状态和转换规则明确下来，AI在这个代码库里写代码时，也就更不容易制造这种矛盾。

CJ随后把话题转向代码库本身。他遇到过一种流行说法：不用管代码长什么样，让AI决定就好。但他的实际经验恰好相反。

> CJ·雷诺兹：我发现，代码库越整洁，AI在里面工作也越容易。代码里如果只有一处负责某件事，AI就更容易沿用它，而不是到处复制出第二套做法。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e403851&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgL1djxh0q67h79O5lJk4syE07BmpRDUhaIb5GyNUubej8IuMDL3Qp660ljvia6OeDgZA4p3AeTaf8TTPcBrdFK4mw1E7fs7MmiaE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*CJ谈代码库结构对AI工作的影响*

他的CLI工具就是一个小例子：过去，写文件的逻辑散在约十处；整理之后，统一从文件管理模块进入。

但只告诉Agent“以后请用这个模块”还不够，下一次它仍可能直接调用文件系统接口。所以他加了一条Lint规则，禁止这种绕路写法。

> CJ·雷诺兹：我把文件写入集中到一个模块，又加了规则，禁止直接调用文件系统读写接口。这样，AI后续改代码时，就必须使用已经定好的封装。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=95a65ed5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgLjgUDNmFrCn2OjZ8ECRS6NHQIOia50rhXcHdVbBuNk3iamUicob0oR8TmA1mQpscicWKJAPichGd6fh3pliaT1yub4j07Nj3OKfScCU%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*CJ说明Lint规则怎样约束Agent的文件读写*

这不是要把AI调教成永不犯错，而是把团队已经做出的工程决定写进代码检查里。一个新同事加入项目，也要遵守同样的约定；Agent不该例外。

## **页面能跑，为什么还要看它怎么写的**

有观众担心，开发者越来越依赖AI，会不会把自己的编程能力用废。斯科特没有劝大家死守每一项旧技能。他说，自己曾熟悉老版本浏览器的各种兼容技巧，现在忘了，并不影响做今天的网页。

但“旧技巧不再常用”和“开发者只剩输入提示词”，是两回事。

他们在对谈中说：有些手写技巧会过时，这很正常。但开发者不能因此把自己简化成只会不断输入提示词的人；为什么这样要求AI、结果又该怎样检查，仍然得想清楚。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bdd0b3db&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgIeHjIh56So7HamayQrYdia1FbXHro8xHQ1aNgiatr23RKg2gicVWHKIgnmxibCjIaWAdKnBLicVkC4QUXJPaLBszVFv2uveMmsISBw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*两位开发者讨论技能变化与工程判断*

斯科特举了一个让前端开发者很容易代入的情况：页面能正常显示，Lighthouse分数也不差；打开实现才发现，桌面端和移动端各复制了一整套DOM。现在看似能用，后面改一处内容，两个版本都得跟着改。

> 斯科特·托林斯基：应用运行得好好的，Lighthouse分数也不错。可你往里一看，整个DOM被复制了两遍，一份给桌面端，一份给移动端。这样的事仍然值得在意。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5fb96312&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgJyqmh1vIXibWKlnpBOaCONpTwVdqbItrlNUwYYmqZLwStOKDbw1jI1yS0sDCsCpUu8ibGtxge8bowywXfdxTJbf7xliaDsA1Orjk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*斯科特谈“能运行”与“写得合理”之间的差别*

他不是说AI生成的页面一定会这样写，而是在提醒：**浏览器显示正常，只说明眼前这次任务过关，不说明以后修改会轻松。**

另一位主持人也提到现实压力：管理层要求“用AI、快点交付”，开发者忙着追赶工具变化，甚至没有余力思考自己究竟学会了什么、放弃了什么。问题未必只是个人有没有认真审代码，也与团队如何安排工作有关。

## **写在最后**

临近结束时，有观众问：现在应用这么容易被复制，为什么还要发布自己做的软件？CJ的回答他正在做一款开发者工具，愿意花很多时间写文档，确保别人知道工具是什么、怎么用。他不想只把功能做出来，再随手让AI生成一份README就发布。

> CJ·雷诺兹：如果真的为产品花了心思，用户会感受到。工具不只是一个GitHub链接；文档、使用体验，以及那些容易被忽略的小地方，都会影响他们愿不愿意继续用。

> CJ·雷诺兹：做应用依然有机会，但你必须在乎它做得怎么样。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f1fa2a8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJAAynLW4fEicJtT1mbVZdez8xwIHjR5yI6TCzFqxuzjN2qg32XfriaWGOMibO2eb3PPdbHOSP9NR0nykxBzsd2KN1e0Nno9NRhrk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*CJ谈应用发布后，开发者仍要认真打磨产品*

回到开头那个问题，AI写完代码以后，程序员是否还管得住？两位开发者没有给出一套万能流程，但他们已经展示了几个具体动作：把状态定义清楚，把重复逻辑收拢，用规则守住代码库约定，检查“能跑”背后的实现，并把文档和体验当成产品的一部分。

代码可以交给AI写。至于**什么该被写出来，什么不该混进项目，做完后是否值得交给别人用**，这几步仍然需要有人在场。

参考链接：

<https://www.youtube.com/watch?v=y9JtCCZP2MQ&t=15103s>

`——好文链接——

别急着用AI裁员！OpenAI首席经济学家：模型会做任务，不代表岗位就会消失

AI工程师不够用了！吴恩达谈AI工程师的四项能力：开发者的基础能力不够，看不懂Agent做了那些取舍

“传统数据库已死”是谬论！ClickHouse数据库总裁：传统数据库不需要推倒重建，Postgres仍是默认选择

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5d52b63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgJo8IcibL07wriaiaN0t4iaYt405QJQd52S3ibRhia2KIgKORYE0Fibf2smpbtn7vlCWnC9qiaXkOggBurrHtVqM78x2BBrQpCP5bO3UyQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a648489b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE08WAbJJdTMja6PvLXj2wheGNzev6OjG8Csq3SHErQQICIXKiatydK3xw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)`

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=15abc0c7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODI5Njc2MA%3D%3D%26mid%3D2655943765%26idx%3D1%26sn%3Da97ccf0d7aadad4b2b95c15fc19d272e)
