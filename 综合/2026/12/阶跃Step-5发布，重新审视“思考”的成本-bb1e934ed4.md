---
title: "阶跃Step 5发布，重新审视“思考”的成本"
source: "腾讯科技"
category: "综合"
score: 82
published: "2026-12-01T13:11:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691574611&idx=1&sn=92721c4660cf443b7525603d9ec4d991"
tags: ["Step 5", "阶跃星辰", "Token效率"]
---

# 阶跃Step 5发布，重新审视“思考”的成本

阶跃星辰发布Step 5，AA智能指数40分位列1T以下参数模型第一，单任务输出Token较Preview减少53%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691574611&idx=1&sn=92721c4660cf443b7525603d9ec4d991)

## 内容

原创 值得关注的 2026-12-01 13:11 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=23553af2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw1ibw5zpw8b9LecUxRYzFrQEFHmNVh436EyibWCHelgibaY8fiaJMBc1WFPelGW5INBFK5GnWw0CsycD0Ik6C0OMeibAEHK8m0a3ox8%2F0%3Fwx_fmt%3Djpeg)

前沿智能成为生产力

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c32839c7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQmK3dYQtkw2g485sa1sia2r01Jbw3JE0JeuAGA8IPyibG1ZvJ6o0PWJdQJYrTltCj2IeCHpE2AlRQ7y3gT7PTRzZLvhuGiaC4uibhM5aeUfFcGo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

文｜晓静

编辑｜徐青阳

12月1日，阶跃星辰正式发布新一代旗舰模型Step 5，同时揭晓了过去一周在国内外开发者社区引发诸多猜测的匿名模型HungerG的真实身份。

11月24日凌晨，HungerG突然出现在阿里旗下AI编程工具Qoder和开源编程工具OpenCode上，限时免费，没有技术报告，也没有公布背后的模型厂商。

有人猜测它是阿里尚未发布的新模型，也有人开始从技术层面寻找线索。

一位模型追踪者尝试让HungerG复述一系列罕见的Token。由于不同模型的分词器存在差异，这可能成为辨认其身份的依据，类似于一种技术指纹。经过多轮测试，线索逐渐指向阶跃星辰此前发布的Step 5 Preview。

与此同时，HungerG的使用量迅速攀升。OpenCode数据显示，11月24日至26日，HungerG连续三天的单日Token使用量超过1万亿，在平台日榜中跻身前三，仅次于DeepSeek V4.1 Flash和腾讯混元Hy4 Flash，并在后续登上周榜第三。

一些开发者注意到，HungerG的生成速度很快，在完成复杂编程任务时，也很少出现此前推理模型被网友调侃的“雷霆大思考”现象。

随着Step 5正式发布，这场关于匿名模型的讨论，也引出了2026年末大模型行业的另一个竞争焦点：当模型已经具备相当强的智能水平，能否用更少的Token完成同样复杂的工作？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2731a034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQmK3dYQtkw1SvlXY33qIl2YZNcOoWZsyD1ribOnX94EvzXSxTuAGFvly232Ck5q17EpcEFy96iasE5kwFic73MicSf6dVUsKLmxIEayd87TQK5o%2F640%3Ffrom%3Dappmsg)

图：匿名模型HungerG上线不到一周，跻身OpenCode平台过去一周模型使用量排行榜第三位。

01

给大模型的思考做减法

Step 5是阶跃星辰面向Agentic任务推出的新一代旗舰基座模型，聚焦Coding与Working两大核心场景。

在第三方评测机构Artificial Analysis（简称AA）的综合智能指数中，Step 5取得40分，较Step 5 Preview的29分提升11分，**在已知参数规模低于万亿的参评模型中位居全球第一**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=caf6d80f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQmK3dYQtkw0xqtVdUN2u3T4Y54ibEiczf9DdPObd3BYfibiaXiaWxfhKnKJfibjZfWdgdGgk66c5cNYxMN1f6TlgqN3QnAjMxE2TCn7KMgcnj1nF0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在智能水平显著提升的同时，Step 5 的任务执行效率进一步优化：Step 5 完成整套评测所需的输出 Token 总量较 Preview 减少约 38%，单任务加权平均输出Token用量较Preview**减少 53%**，**Token Usage表现位居国产模型第一**（按各模型最高思考强度统计）；单任务加权平均API成本**降低 36%**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b8cab23&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQmK3dYQtkw0rGgOTYKicBdnD5JXdP18cfEmUianiab0nJdCTb4lKTJ5sURq27RpLtLX6P06beazRiaKDibPOXU5jMCGvAj74aialH3n92q3UkeU8o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f9f4d95&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQmK3dYQtkw1U1pib3mXk7CCgwpYtiaSSVd6kSHpasQ1ibhzHIdsoVHyw4tDJud8lWabtm7WNAau8jp0Jc5KFEjiawfAl1y4Yz65esT6lXg347iaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在Artificial Analysis的智能水平与评测输出Token总消耗综合比较中，Step 5**进入高智能、低Token消耗的最优象限**，进一步拓展智能与效率的边界。**这也是阶跃追求“能效前沿”的核心目标：用更少的Token，实现同等甚至更高水平的智能。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1bab0d65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQmK3dYQtkw1eJJwCcWzxGXUEYoECxc2ON7oW9QoeIictQgBZGV3hJI1LTVyGh4MciaibicVNL42bjpNDHflaX2E2cVrD3YgAnaOXsIWj1Iyd3hA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

今年10月15日，阶跃开放了Step 5 Preview的模型权重。这是一款拥有6000亿总参数、270亿激活参数、支持100万Token上下文的混合专家模型（MoE）。Step 5正式版延续了Preview的模型架构，保留了总参数、激活参数和100万Token上下文配置。

Preview采用了一个比较鲜明的架构思路：窄而深，拥有92层Transformer网络。按照阶跃披露的技术思路，更深的网络结构可以让模型在处理输入信息时完成更多隐式推理，减少对外显思维链的依赖。

这对Agent尤其重要。

以修复软件Bug为例，模型需要先阅读代码，定位问题，再修改文件、运行测试，最后根据报错继续调整。每完成一步，模型都可能重新读取上下文、分析结果并生成下一轮操作。如果每一步都伴随着冗长的推理，一项普通的代码修复任务也会消耗大量Token。

Step 5 Preview此前已经具备较快的生成速度。根据Artificial Analysis公布的数据，其每秒可输出156个Token，但完成整套综合智能评测仍需消耗约1.29亿个输出Token，高于同档开放权重模型的中位数。这意味着，模型虽然生成得快，但完成任务所需的Token仍有压缩空间。

Step 5正式版延续了Preview的架构，并进一步优化冗余推理、工具调用准确性，以及复杂软件工程和专业工作的执行能力。

在Step 5的后训练阶段，阶跃将任务完成时间（Task Latency）作为核心优化目标之一。对于需要持续工作数十分钟甚至数小时的Agent而言，影响任务完成时间的因素除了模型本身的生成速度，还有等待工具返回结果、重复推理、错误修正等环节。

减少Token消耗，并不意味着一味缩短思考过程，更重要的是让模型学会合理分配推理资源。在相同的Token预算下，减少无效推理，可以为有效探索、实验和结果验证留出更多空间，反而有可能提高任务成功率。

与此同时，Step 5进一步增强了自主验证和纠错能力，让模型能够根据执行结果不断调整，减少人工监督和干预。对于Agent而言，效率的提升需要贯穿从接收任务到交付经过验证的成果的全过程。

这一思路也被应用于阶跃自身的模型研发。通过让模型参与自身研发，阶跃可以在相同的Token预算下验证更多研究想法，缩短实验与反馈的周期，再将研究成果用于下一轮模型改进。这种递归自我改进（Recursive Self-Improvement，简称RSI）的研发方式，也是Step 5从Preview演进至正式版的技术路径之一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3ff2f1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQmK3dYQtkw1psNZPjOiaI1lLc1b6Pr47FhYyUj2DuISia0ibYUNicncDicZBwN4kxYxrynARXDbxQibQrBrWxGAwicK4Q6h4qyIsAGQ2IfMAic5eiaWU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图：Artificial Analysis综合智能指数榜单。Step 5取得40分，较Step 5 Preview的29分提升11分，位居全球万亿参数规模以下模型第一。

HungerG匿名测试期间，开发者已经做过一些横向比较。

一位开发者使用相同提示词，让HungerG和GLM-5.4分别以最高推理强度完成一项创意编程任务。按照其公布的数据，GLM-5.4耗时约100分钟，消耗约800万个Token；HungerG则在约15分钟内完成，消耗约500万个Token。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b0f590e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQmK3dYQtkw2B3yWbpjEnkcpuIU44Wr1kiagNWOUEdhcoTt4yW5tcRuGN7A4zSibr9QPFD6JagxP2gIkNv1VjllwnDkjNYSh1stE7zibUibtbomo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

另外一位开发者@Bhavy分别让HungerG和DeepSeek V4.1 Flash完成公鸡奔跑、建筑物倒塌和鲸鱼跃出三个动画场景。按照其公布的测试结果，HungerG在三个任务中都更快：生成公鸡奔跑动画耗时5分钟，DeepSeek V4.1 Flash用了16分钟；建筑物倒塌场景分别耗时2分钟和12分钟；鲸鱼跃出场景中，HungerG经过一次重试用了8分钟，DeepSeek用了18分钟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6cfaeeea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FQmK3dYQtkw2hqx3ibTAJ2BFB6V4YX8v5ZHdolqPj6WzxphBz5vicYVNBXFA1cRPBp2eFjGcR4ag6NjqpmNm7RoMftzVHZlMx6d6p4rD5TUDq0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

02

用“升级版鹈鹕”试试Step 5

模型能不能少用Token完成任务，最终还得看实际表现。

我们设计了两项难度递增的创意编程测试：先让Step 5制作一辆带有复杂机械结构和交互功能的蒸汽朋克自行车，再让一只鹈鹕沿着莫比乌斯环骑行。

第一个测试考验SVG绘制、动画和交互实现，第二个测试增加了数学与三维空间运动约束。除了最终效果，我们还记录了两项任务的Token消耗、执行步数和完成时间，看看任务复杂度增加后，Step 5的效率会发生怎样的变化。

Case 1：一只鹈鹕的蒸汽朋克自行车

鹈鹕骑自行车已经成为大模型编程能力测试中的经典题目。这一次，我们增加了一些难度。

我们要求Step 5绘制一只骑着蒸汽朋克自行车的鹈鹕，嘴里叼着一条活鱼，车后座载着一个透明鱼缸。自行车需要展示内部机械结构，齿轮、链条和车轮按照正确的传动关系运转，鱼缸中的水面也要随着加速和刹车发生变化。

整个作品采用原创SVG绘制，结合达·芬奇机械手稿与复古彩绘风格，并提供挡位切换、速度调节、刹车等交互功能。

Step 5生成了一个风格统一、机械细节丰富的交互网页，呈现出复古机械手稿的视觉效果。

这项任务共执行75步，累计Token用量约620万，其中输出Token约7.6万，模型与工具调用用时合计18分29秒。

Case 2：鹈鹕的莫比乌斯环骑行

第二项任务增加了数学难度：让鹈鹕沿着悬浮在宇宙中的莫比乌斯环不断骑行。

莫比乌斯环只有一个面。如果沿着环的中心线运动，骑行一周后，鹈鹕会回到原来的空间位置，但局部朝向发生翻转；骑行两周，才能恢复最初的姿态。

模型需要理解这一数学特性，并通过Three.js实现连续的空间运动，同时提供第一人称视角、速度控制和数学演示功能。Step 5完成了莫比乌斯环的三维建模，采用的数学参数方程及接缝条件也是正确的。

在HungerG匿名测试期间，海外开发者社区出现了不少有趣的案例。

一位开发者@sakatayasha则给HungerG布置了一个复杂的任务：从零制作一款名为Sunset Bay的开放世界游戏。

整个过程只用了54分钟。HungerG没有调用外部素材，而是利用Three.js搭建了一座可以自由探索的3D城市，并围绕驾驶、警察追逐和任务系统，构建了一套相对完整的游戏体验。

游戏中设计了5种不同类型的汽车，每辆车都有不同的驾驶方式和操控体验。玩家驾驶车辆在城市中穿行时，如果不断触发游戏中的违规行为，通缉等级就会逐步上升，警察随之展开追捕。

城市还拥有完整的昼夜循环。随着时间变化，场景光照会从白天逐渐过渡到夜晚，建筑和街道上的霓虹灯也会陆续亮起，让同一座城市呈现出不同的视觉效果。

除了自由驾驶，HungerG还实现了3个可以实际执行的游戏任务，并加入小地图、手机菜单和照片模式。玩家不仅可以在城市中移动，还能通过这些交互功能探索游戏世界、触发任务和记录场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4789a5cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FQmK3dYQtkw0ulwnELtQCJpcz2PWUJgCsSStbNOnic5ncCmcAhS8d0WiaOWyxTkevpb7qG4MjRC5tqibDyjqXeZKMEVVUxH3myR95tvT51L4G7M%2F640%3Ffrom%3Dappmsg)

Sunset Bay开放世界游戏实机画面及功能展示

从最终成果来看，这已经不只是一个能够展示画面的3D Demo。模型需要同时处理城市场景搭建、车辆控制、游戏状态管理、警察追逐逻辑、任务触发和用户交互，将一份庞大的需求简报转化为一个可以实际游玩的游戏原型。

另一位开发者@gengdaJ用HungerG完成了一项城市级3D建模任务：从零还原重庆洪崖洞、千厮门大桥和来福士广场的夜景，整个项目耗时约5小时。

开发者表示，自己并不懂编程，而是通过自然语言向HungerG下达指令，让模型在后台调用无头Blender完成建模。

为了还原山城复杂的空间结构，HungerG首先从OpenStreetMap等开源数据源获取地图和地形信息，重建洪崖洞周边约800栋建筑、1300多条道路及176段山城步道，并按照真实高度还原来福士8座塔楼、千厮门大桥64根拉索和洪崖洞11层吊脚楼。

完成基础场景后，模型又导入34个3D资产，并通过四路并行代码任务制作夜景效果：包括沿江高楼的动态霓虹灯牌、大桥车流和游船灯光、洪崖洞红灯笼及崖壁照明，以及道路灯光和嘉陵江薄雾。

此外，开发者还让HungerG先分析旁白和背景音乐，根据声音节奏确定六个镜头的时长，再开始生成画面。

从地理数据获取、城市地形重建，到3D资产整合、动态灯光和镜头编排，HungerG完成的已经不是单纯的代码生成，而是一套涉及多个工具和制作环节的3D场景工程。

03

从Token单价到任务单价

从制作一款开放世界游戏，到重建重庆洪崖洞的夜景，开发者交给AI的任务越来越复杂，模型持续工作的时间也从几分钟延长至数小时。过去几年，大模型每百万Token的价格不断下降。但随着AI从聊天走向自主工作，单个任务的Token消耗也在迅速增长。

即使Token单价足够低，如果模型频繁陷入冗长推理、重复操作，或者需要人工介入纠错，实际使用成本依然可能很高。

对于企业和开发者而言，比Token单价更有参考价值的，是修复一个Bug、完成一份财务报告、制作一款游戏的实际成本。

这也是阶跃追求“Token Efficiency ”的产业背景。模型智能水平的提升，需要与任务执行成本的下降同步发生。随着Agent应用的普及，模型的选择权可能越来越多地交给软件，由软件根据任务难度、完成质量、时间和成本选择合适的模型。

AI的能力边界决定了它能做什么，成本则决定了这些能力能在多大范围内被使用。当完成同一项工作的成本不断下降，原本没有商业价值的应用也可能成为一门生意。这也是模型效率提升更深层的产业意义。

推荐关注

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7d69ad46&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FQmK3dYQtkw2Doox265QRrECqU7jHU6P5vBvQTIselk3MTQ2wruVun7K0dGA6TSvibKA0SNzLF0fVuuObibP18Csd1jZiaJvFVBwxaibDX6rwt3A%2F640%3Ffrom%3Dappmsg)

|  |  |
| --- | --- |
| 一键关注,明天见 | 看完点个爱心点个赞 |

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8f2cf213&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjc1NjM3MjY2MA%3D%3D%26mid%3D2691574611%26idx%3D1%26sn%3D92721c4660cf443b7525603d9ec4d991)
