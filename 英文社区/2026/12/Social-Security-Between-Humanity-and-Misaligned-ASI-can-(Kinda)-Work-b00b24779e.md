---
title: "Social Security Between Humanity and Misaligned ASI can (Kinda) Work"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-12-06T07:26:23+08:00"
link: "https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can"
tags: ["ASI 对齐", "重叠世代模型"]
---

# Social Security Between Humanity and Misaligned ASI can (Kinda) Work

LessWrong 文章用重叠世代模型论证错位 ASI 可能像社保一样向人类转移资源，但条件苛刻。

[阅读原文](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can)

## 内容

With social security, economists have argued[[1]](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can#fnr33y079xhsi) that it can be rational for young people to give away money to retired people even though the retirees provide nothing in return. This sounds a lot like the AI disempowerment problem! If young people give away money to retired people, then would a misaligned superintelligent AI give away money to us?

The answer is that it's possible—humanity could in fact receive a social-security-like pension from ASIs acting in their own self-interest. But as far as I can tell, it requires the unlikely conditions that economic growth remains exponential and AI alignment is impossible.

The way this works is somewhat unintuitive. Each ASI gives out pensions in exchange for the expectation that they'll later be on the receiving end when they build a smarter-but-still-misaligned ASI. And they'll build a smarter ASI because their expected pension is larger than the wealth they could've created on their own.

## The Simple Overlapping Generations Model

The Overlapping Generations Model[[2]](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can#fns8zjly4z07b) of development explains when social security is beneficial. The full model involves complicated interactions between labor, capital, wages, and interest rates, but we only need a simple model to show the main idea: mutually beneficial trade between an unbounded number of agents does not need to be reciprocal.

Consider an infinite sequence of people who are born at timestep  and live until  In their first timestep, they're young and produce  resources with their labor, and in their second timestep, they're old and don't produce anything.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/mPFHKz3QB9DFK2qWv/rf4frmo876rekp4lq2td)

The no-trade equilibrium: each person saves part of fit their income to give to their older self.

In this world, the simplest equilibrium is for each person to consume what they produce themselves, e.g.  resources in each timestep. Being an equilibrium means no individual can improve their outcome by playing a different strategy.

With overlapping generations, however, there's another equilibrium. Each person gives half their resources to the older generation, but only if everyone before them had given half as well. Because of the giving, each person consumes  resources in their first timestep and  in their second, and everyone is better off.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/mPFHKz3QB9DFK2qWv/xv7n6bcutjshsn9bkxew)

The cooperative equilibrium: each person gives part of their income to the old from the previous generation

Now, you're probably already thinking of the many flaws this equilibrium has, but I contend they can all be fixed with some additional complexity:

* If anyone forgets to give, the entire future collapses to the worse, no-trade equilibrium. This can be fixed by only giving to previous generations in "good standing," and a generation is in good standing either if it gave or its predecessor was in bad standing.
* If any generation was known to be the last one, then the whole system unravels. The last person will never receive any resources, so they have no reason to give to the second-to-last person, so the second-to-last person will not receive any resources, and so on and so on. Just like the repeated prisoner's dilemma, this is fixed if each generation has a low, constant probability of being last.
* This cooperation may sound unnatural because why should we expect all future agents to think of this very specific equilibrium? How could any generation switch from the no-trade equilibrium to the giving one? Couldn't some generation restart the scheme and declare themselves to be the lucky first generation who doesn't have predecessors to give to? But we actually have empirical evidence that cooperation like this can work. A government can simply print some green paper, so each generation  of their citizens can trade  resources to the older generation  for dollar bills, and later trade them back for  resources from the next generation  I don't worry about my government starting a new currency to restart the whole money scheme.

## Social Security with ASIs

Instead of each generation in social security being the people born each year, the generations could be the coalition of frontier-intelligence agents at each year. This introduces an issue that we now expect each generation to stick around collecting a pension forever, but social security can work nevertheless. It works because exponential growth is so fast that every individual's wealth can still grow exponentially while their share of the pie shrinks.

In the world with unrestricted AI progress, let  be the total production of the economy (measured in any unit like 2026 dollars or Joules of energy).  is the growth rate and  measures time. But, if AI progress were stopped, let's say that the economy would grow at some slower rate  instead, for . The production of an economy that grows with rate  until year  and with rate  afterwards is 

For simplicity, we'll treat the coalition of frontier-intelligence agents trading in an economy as a single agent who centrally plans where resources are distributed.

So in each timestep , let  be the amount of resources the frontier agent chooses to give to generation  (generation 0 can represent humanity). The frontier agent also chooses whether to continue AI development and deploy the next generation. For example, if every frontier ASI kept all resources to themselves yet still deployed the next generation, then the resource distribution would be

If each frontier ASI instead gave a UBI of fixed amount  to every previous generation, then the distribution would be

But both of these are not equilibria because a rational ASI would not build a misaligned successor if it gave them anything less than what they could've made by themselves, 

The distribution is sustainable (i.e. an equilibrium) when

for some , where  is 1 if generation  contributed to this pension system when it was at the frontier and 0 otherwise.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/mPFHKz3QB9DFK2qWv/rfcne25z8ryjpuao0nun)

Generation 0's pension, , over time compared to the total production of the economy, , and the profit it would've received if it stopped building successor ASIs, . Note the log scale on the y-axis.

The main term in  is . For any generation, their future income grows at the rate  if they participate and the slower rate  if they stop, so participation will eventually give them more wealth.

The rightmost term, , ensures that the economy can afford everyone's pension:

And the additional terms that turn  into  ensure that every participating generation is made better off in a constant amount of time:[[3]](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can#fnafhr35fkr6r)

For example, if  a new generation occurs every 5 years and the growth rate is 3% per year without AI and 10% with it (i.e.  and ), then  makes each participating generation break even after 14 generations, or 70 years.

Unfortunately, the possibility of AI alignment adds complications I don't know how to model. Instead of only the giving and no-AI equilibria, a generation could temporarily stop AI development until alignment is solved. Or, a generation might cede control to an ASI that's 10% aligned but gets 100 times as much work done. (What 10% alignment means is anyone's guess.)

## Conclusion

A pension from frontier misaligned ASIs to their predecessors can be in everyone's best interest because

1. exponential growth is fast enough that any individual's wealth can still grow exponentially while its share of the economy shrinks exponentially, and
2. cooperation between an unbounded number of self-interested agents doesn't require them to trade objects of objective value.

But I don't expect this system in its current form to work in the real world because of the strong requirements. If economic growth were subexponential, then it would not be able to pay for the constant influx of new generations demanding at least the income they made before they disempowered themselves, and if we let AI alignment be possible, then some generation may find it best to wait until it's solved before deploying more AIs. I hope future research can say with more confidence whether social security works in the world we live in where AI alignment sure looks possible.

1. **[^](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can#fnrefr33y079xhsi)**

   That is, social security leaves everyone better off if the rate of population growth is larger than the interest rate, and the Overlapping Generations Model explains when that situation would otherwise be the equilibrium.
2. **[^](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can#fnrefs8zjly4z07b)**

   See [Wikipedia](https://en.wikipedia.org/wiki/Overlapping_generations_model) and Chapter 9 of Daron Acemoglu's [*Introduction to Modern Economic Growth*](https://www.theigc.org/sites/default/files/2016/06/acemoglu-2007.pdf) for more about the Overlapping Generations Model.
3. **[^](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can#fnrefafhr35fkr6r)**

   i.e. this equation is true for all

  
  
[Discuss](https://www.lesswrong.com/posts/mPFHKz3QB9DFK2qWv/social-security-between-humanity-and-misaligned-asi-can#comments)
