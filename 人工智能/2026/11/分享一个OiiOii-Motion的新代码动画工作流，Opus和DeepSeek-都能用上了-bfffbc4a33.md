---
title: "分享一个OiiOii Motion的新代码动画工作流，Opus和DeepSeek 都能用上了"
source: "卡尔的AI沃茨"
category: "人工智能"
score: 70
published: "2026-11-23T17:36:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247514084&idx=1&sn=d2ece78f940498f06f3da2fd31e228c3"
tags: ["OiiOii Motion", "代码动画", "Opus 5.5"]
---

# 分享一个OiiOii Motion的新代码动画工作流，Opus和DeepSeek 都能用上了

OiiOii上线Motion代码动画功能，支持Opus 5.5与DeepSeek V4.1 Flash，通过生成动态网页代码渲染视频，作者实测对比。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247514084&idx=1&sn=d2ece78f940498f06f3da2fd31e228c3)

## 内容

原创 AI沃茨 2026-11-23 17:36 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8704b95e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FVNz1x8bH8Fx4zKJ5J1pb7iaHF6nY5o7INOtXj8jW790WZMPKcgMD0EPnTib9icXInoPkqoMOtLTlSsqn9IOBBWl2752pzJZZw51zmNTic1y4Libw%2F0%3Fwx_fmt%3Djpeg)

成本砍到1/20

前几天我刚带大家测完OiiOii的全能复刻，当时试了直接在里面 Opus 5.5去复刻现成的爆款动画。

[在OiiOii用Opus5.5+S2.5批量复刻6类高质感视频后，这一次，传统拉片过时了](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247512826&idx=1&sn=fdd3e41e187617ba3c12a85dad0d42d9&scene=21#wechat_redirect)

结果文章发出去没两天，后台就好几个朋友跑来问我，说照着别人的原片去做感觉还是缺了点灵魂，如果就是纯想把自己脑子里的一个动画点子从零做出来，OiiOii 能搞吗？

还真让说着了，现在能了。

他们刚上线了一个叫 Motion 的代码动画新功能，专门用来做代码动画。

![这是OiiOii Motion的操作演示界面，整体以深色为背景，顶部白色文字标注“用OiiOii Motion做产品功能演示”。界面中间的输入框内给出提示需求：为设计活动创作一段黑白风格、大标题、充满节奏感的motion动画，下方可设置画幅比例16:9、时长30秒等参数，底部标注该生成操作基于Oii Opus 5.5引擎，界面周边还点缀着白瓷瓶、代码字符、装饰贴纸、网球拍等趣味轻量元素。](https://wechat2rss.bestblogs.dev/img-proxy/?k=21aa574f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FVNz1x8bH8FzHAE7DgxYf62USZBibz7CbxzknKHq13APN0wMdEYFyXxUjv5A6sNFfAdAlAdFpcPXVUbaBI8UwlWcquq9xCOuVcqdwTtQQ0f3g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为了看它跟普通的 AI 生视频到底差在哪，我干脆拿我们自己维护的 GitHub 开源仓库 `LearnPrompt/awesome-seedance` 当小白鼠，想给这个收录了 1070 条核实案例和 86 个视频 Skill 的项目搓一条像模像样的发布宣传片。

话不多说，直接看两边跑出来的对比，

差距一眼就能看出来了吧。。。

上面的传统视频模型一旦碰上网页 UI 界面、代码框和中英文排版，就很容易糊成一团鬼画符，而且只要你想改里面一个数字，基本上就得整条重新烧积分继续抽盲盒，真的很要命。

下面的OiiOii Motion，底层是让大模型直接编写带排版、图形和运动曲线的动态网页代码，再在云端渲染成视频。不管镜头怎么推拉缩放，里面的仓库截图和文字边缘都很清晰，音乐音效也都给卡点搭配好了，完成度非常高。

试完这个小对比之后我就来劲了，想看看如果不用现成的截图和模板，纯靠自己写一段话，它能不能从零做出一条长一点的完整片子。

那目前Motion支持的**画幅有16:9、9:16 和 1:1，时长可以做到15 秒到180 秒，模型有Opus 5.5，还有个便宜很多的DeepSeek V4.1 Flash**，至于这两个模型怎么搭着省钱，后面我给大家细讲。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48715da1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FVNz1x8bH8FzwiaTia4HzON4IkzRrTn2WTHRABo2CcPDBUaarJJfldWg9dNvwCymVcX4kEfOHIYXOZBoRNibh5UAfN31lJ72dsxhKiaeyxxETwfU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这次我想了一个比较考验连续递进和实时数据的损招脑洞，如果人打喷嚏的速度每次翻十倍，身体和周围街道会发生什么，而且要求左上角一直挂着一个实时风速仪表盘，做出来的效果是这样的。

我选了横屏和DeepSeek V4.1 Flash，只丢了一句大白话进去，让他自己分析时长并进行画面设计，

![这是OiiOii平台的操作界面截图，界面顶部显示任务主题为“打喷嚏十倍风速搞笑科普视频”。界面中显眼的亮粉色输入框里，是用户提交的大白话需求：要求制作一个分阶段升级的搞笑科普视频，设定人打喷嚏的速度每次翻十倍，展示身体和周围街道随之发生的变化，同时在画面的左上角实时显示风速仪表盘。这正是用户向AI提交的初始提示内容，对应前文提到的用户仅输入一句大白话让AI自主分析时长并进行画面设计的操作环节。](https://wechat2rss.bestblogs.dev/img-proxy/?k=e208fc65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FVNz1x8bH8FxYVgkiaq9cG8GtWcBJOVuQFrAak1raAz88bXGkjGPGLB1sOliaylq0EjmDyb8Zb9gjZUVghKxiaic06ibBicbPEkrozwicWpVLA2KvjI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

点完提交，它在后台不是直接开始敲代码，而是先做了一套非常清晰的编剧推演。

它把这一句脑洞拆成了严谨的分段升级结构，前几秒立住概念，中间把 6 个等级按每级 7 秒匀速推进，每一级严格按真实物理速度去算破坏力，从微风、超音速一路升番到宇宙速度和动能爆炸，连左上角对数风速仪的数值跳动和片尾的幽默吐槽都提前排好了。把整条片子的叙事节奏和数据骨架锁死之后，它才开始动手写代码和串联多模态。

![这张图表是关于横屏搞笑科普动画的创作细节说明，对应文档中DeepSeek进行编剧推演、设计动画内容的环节。图表明确了动画的整体规格为16:9、1920×1080分辨率，总时长49秒，同时拆解了动画的内容节奏：0-4秒为片头，标题点明核心主题；中间每级7秒的6个等级风速升级环节，从16km/h的微风到1,600,000km/h的宇宙速度，对应不同的风速数值、画面效果及街道/物体的变化，还标注了风速仪表盘的刻度设计；最后3秒为片尾，给出幽默收尾的内容要求，所有内容都紧扣动画“打喷嚏的速度”这一核心科普主题。](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebf0dd6d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FVNz1x8bH8FzyX6KH7HQU6HON0u3KkahksHBqSOeMAPSstHia4wCQkapxYPqnoahLTcP9fKk3RMqG5KSlrR5TPNS9ibVL9kDpgqAwlPwhovibF4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

更让我有点意外的是它交付前还会自己做一轮质检验收与自动纠偏。比如在把成片端出来之前，它自己在后台按时间线试混了一遍，查出来音爆和爆炸声叠在一起容易破音，就主动把响度压低到负一点六分贝防爆音，还顺手核验了旁白没有吞字杂音，把重叠但听着自然的地方主动跟我报备了一声。

然后做完就是刚刚看到的样子。

坦率的讲，你要是单拿动画电影的美术标准去挑里面的小人和楼房，它就是很基础的扁平几何卡通画风，肯定谈不上什么视觉奇观。而且AI 一次直出的初版肯定不是十全十美的，那在OiiOii Motion里想要修改视频其实非常简单，比单用视频模型局部重拍要好用很多。

比如说我看完初版的时候，想在第 6 秒鸽子被喷嚏吓飞的地方补一个翅膀扑棱的音效，结果敲字太快手滑打成了在第 0.6 秒处增加翅膀扑腾的音效。我发出去才发现打错了，但Agent自己去查了一遍画面和时间线，回来告诉我 0.6 秒还是片头标题，既没喷嚏也没鸟，它看了一眼第 1 级打喷嚏在 5.8 秒、鸽子在 6.0 秒起飞，直接帮我把音效精准落在了第 6 秒上。

![这张图呈现了用户与智能助理的交互对话界面，直观还原了前文提及的时间标注手滑出错的场景。用户最初误将添加鸟扑棱翅膀音效的需求，标注为在0.6秒处执行。名为“艺术总监”的智能助理耗时2分40秒核对画面与时间线，指出0.6秒还处于片头标题时段，既无喷嚏也没有鸽子，通过抽帧核查确认喷嚏在第5.8秒出现、鸽子在6.0至6.2秒起飞，最终将扑翅膀的音效精准调整到第6.0秒，同时也告知用户若确实需要设置在0.6秒可再进行调整。](https://wechat2rss.bestblogs.dev/img-proxy/?k=74a527ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FVNz1x8bH8FxSpytGicNARicKxQZzzCmFcbQibFtc22ibXoQ3JIl6qBqLzE1F9Jfx9os5ibicnKNUJZnfez0IBA5C7eYab3F5JBuS0ficBKibczmdOy4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

然后我想改局部画面，就是看到第 4 级小人压缩空气变成人形火箭往天上蹿的那段，我觉得脚底下少点推背感，也可以左下角对话框里直接提要求，

![这张图片展示的是一处内容修改相关的操作界面，核心标注的红色框内明确要求：在27秒处，在人的腿部正下方加上与人类朝向一致的火箭喷射火焰。界面下方为艺术总监的处理结果说明，火箭喷射火焰已按要求添加，从27秒开始接在腿部正下方，火焰样式为脚下灰色小喷口喷出的三层火焰，外层红、中层橙、内层亮黄，火焰会闪动且忽长忽短，长度最多约260像素，火焰方向会随人体移动转动，起始时间及状态也做了详细说明。](https://wechat2rss.bestblogs.dev/img-proxy/?k=33fec187&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FVNz1x8bH8Fz0ls7Mzxia0qtoIqh98TRFHcxNOzicvNF1Az6jyGXhdPmW9SYTIdtNpan9czHqQxjId2RDnf1GTcR5wb9oqibvhztPic0jaarpWiaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

除了在对话框里动嘴皮子让它改，底下的多轨时间轴也把画面、每一段旁白和鸟叫火箭音效排得清清楚楚，想微调哪句配音的气口或者裁剪长短，直接拿鼠标在轨道上拖就行。如果是独立文字层的标题，还能直接在预览画面或右侧面板里改字调色，完全不花积分，全部顺眼了点右上角就能导出1080P或4K的MP4 视频。

![这是一款AI图文动效制作工具的操作界面截图，直观呈现了该工具的核心使用逻辑：界面左上区域展示实时生成提示语对应的卡通城市场景预览，画面下方标注了当前生成的内容说明。界面右侧排列着多类动效、音效素材选项，支持用户直接选用现成素材套用到作品中。界面底部是时间轴编辑区，用户可以像修改PPT一样拖拽调整各内容元素的排布，契合文档中提到的顺着时间轴调整作品、无需堆砌冗长提示语的使用技巧。](https://wechat2rss.bestblogs.dev/img-proxy/?k=75e33afa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FVNz1x8bH8FxMduoG17vz7gThBURFtZrC3sPzSOWbuaFib02ftVGFdBPVGseArPZu8JFVwdG8pS0bCiaBAIS6lL9uIOhSucGdNpuHzR6YFUgYc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个视频做下来，我的很大感受是在写提示语的时候尽量别写那种几百字的分镜小作文去难为它，定个大方向、把声音感觉说了就赶紧撒手，让模型自己去排，有现成图片视频就直接扔进去，别在那硬憋形容词，更别指望拿它去捏什么写实大片，它真正厉害的就两件事，字排得干净、数据算得准，剩下不顺眼的地方，顺着时间轴像改 PPT 一样挑刺就行了。

要是你刚开始玩还没找准感觉，或者平时日更想偷个懒，输入框底下的灵感区其实还放了 25 套现成的动效模板，从玻璃律动、纸张拼贴到像素闯关都有，鼠标移上去点一下做同款就能直接按槽位填空套它的架子，

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3fd07b49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FVNz1x8bH8FwzBdKKW3VtjBfuAiaxzkAtvZrEwSceIoPAlMqsTOia3ibZ5550572l8hMNMD3icTK9hicZ7DmQ6N5B5iam0R7hNkRoib8Io7s1EnrFic4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

关于使用模型，说实话DeepSeek V4.1 Flash肯定是没有Opus 5.5那么厉害的，遇到复杂多阶段推演或者立体交互大概只有 Opus 七成左右的效果，但它实在太便宜了，价格只有 Opus 5.5 的二十分之一，平时拿来套模板或者跑日常扁平科普，成本低到几乎不心疼。

除了上面两条，我这几天还顺手把平时做内容和做产品最常碰到的另外几类场景也跑了一遍，一共攒了 5 个不同路子的真实成片，大家自己上手可以直接按下面这四个方向对号入座。

第一种路子就是做软件产品、App 或者开源项目宣传片。就像最开头我给 awesome-seedance 跑的那条二十秒发布片一样。

如果你不想自己从头憋分镜，直接用模版里的玻璃律动或者极光变形产品发布模板，按里面的槽位把品牌主张和动作短句填进去，出来的界面和命令行干干净净，省掉了去外面找工作室花大几千块做宣传片的开销。

第二种是做日常知识科普、健康生活或者商业拆解。平时做科普视频最头疼两件事，一是查资料核数据太费时间，生怕讲错一个数字在评论区翻车，二是纯口播太干巴。我什么背景资料都没喂，只丢了一句命题进去，让它用沃克斯纸张拼贴的风格讲讲一罐冰可乐喝下肚后的 60 分钟身体里到底发生了什么，

跑出来的这条43 秒成片，里面的可乐罐、血管和大脑虽然都是很克制的极简剪纸贴画，但米黄色牛皮纸底纹配上绿底白字的时间签，看着就挺舒服。**更重要的是它内置了DeepSeek搜索接口和核验信息的 Skills，在后台先自己把一罐 330 毫升可乐含糖约 35 克、30 到 60 分钟血糖冲顶回落让人犯困这些医学常识核对准了，再跟着旁白实时画出毫秒不差的血糖折线图和反复喝可乐的红色过山车曲线**，连片尾结论都很克制地落在慢一点喝更实际。这种偏平面的日常图解片，平时直接切二十分之一价格 DeepSeek V4.1 Flash跑就完全够用了。

第三种呢，是做抽象技术原理解析、课程课件或者动态数据看板。像我们平时讲大模型底层原理或者做季度业务复盘，光靠嘴讲词向量、注意力机制这种看不见摸不着的概念，观众三秒钟就划走了。我专门跑了一条一分钟的一次提问的旅程，看它怎么拆解按下回车之后 AI 的回答是怎么在不到一秒里算出来的，

这条片子画风也不花哨，走的就是很工整的教科书路线。但它把大模型黑盒讲得太清楚了，直接把一句话拆成方块、查向量、连出注意力弧线、再按概率逐字蹦出回答，两百多步抽象计算一分钟理得明明白白。平时拿来做技术课件，或者把里面的图表换成行业数据，改几个数字就能直接复用。

第四种是我自己很喜欢的，就是做趣味闯关算账、职场吐槽或者长视频里的中插梗。我用复古 RPG 游戏掉血闯关的形式，跑了一条 40 秒的月薪一万五是怎么花光的，

像素小人画风虽然朴素，但代码动画在这里有个传统视频模型比不了的绝活，就是计算准确。而且状态变化完全听指挥。房租外卖每一笔扣款不仅带受击震屏，血条长度按比例缩短变色，左边的小人也真的从西装整洁一路挨揍到头缠绷带、最后破烂倒地。平时做视频想插一段算账梗或者趣味中插，做起来巨省事。

把这 5 个不同路子的片子全折腾完，我大概也看明白OiiOii做这套东西的想法了。

把前几天的全能复刻和今天的Motion搁一块看，他们其实挺务实的，压根没想着硬憋一个什么都能干的万能视频模型。

真要拍人物微表情、电影光影和写实画面，那就交给 Seedance 2.5 这类视频模型去干，一旦碰到产品界面、实时仪表盘、原理解析和加减法算账这种容不得字糊成一团、数算成糊涂账的活儿，就干脆切回代码动画。

而且多模态的串联挺丝滑的，需要补素材的地方它自动调 Seedream 或 GPT Image，中文配音直接调 Seed Audio，做英文出海内容能换 ElevenLabs，背景音乐和音效顺手调 Suno 生成，最后整整齐齐放进时间轴。

顺便提一嘴，现在已经真有公司拿它把正儿八经的产品短片做出来了。

像最近 OiiOii 跟观猹搞了个联合招募，我看到有几家创业团队直接用 Motion 搓出了成片，完成度确实相当高。

我自己做内容这几年挺有感触的，很多时候脑子里突然冒出一个好玩的讲法，比如突然想算算打喷嚏翻十倍会发生什么，或者刚整理完一个开源仓库想做条体面的短片，兴冲冲打开 AE，然后叹口气把软件一关，跟自己说算了，太麻烦了，还是截张静态图凑合发吧。

其实挺多有意思的东西，最后都是停在了这句算了上面的。

现在这种工具把这个槛讲的越来越低，最让我觉得舒服的是以后半夜脑子里再蹦出什么古灵精怪的脑洞或者刚做出来的新玩意儿，不用再劝自己算了，随手敲两行字就能把它做出来看看长啥样。

我觉得这就挺值的了。

@ 作者 / 卡尔

---

最后，感谢你看到这里👏如果喜欢这篇文章，不妨顺手给我们*点赞｜在看｜转发｜评论 📣*

如果想第一时间收到推送，不妨给个星标🌟

如果你有更有趣的玩法，欢迎聊聊🤝

更多的内容正在不断填坑中……

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ddfe60e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FYEhakvKZjXmCDLEEW1wClZOVGFURjmibJmciaYLNhp0N55Y6mPiaCj01eV8yzACqDvWDhicbPm07Wu7bboATuKgAbA%2F640%3Fwx_fmt%3Djpeg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f36baf82&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTk3NzYzNw%3D%3D%26mid%3D2247514084%26idx%3D1%26sn%3Dd2ece78f940498f06f3da2fd31e228c3)
