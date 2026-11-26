---
title: "A Miller-Rabin Test for Alignment"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-27T07:28:36+08:00"
link: "https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment"
tags: ["对齐测试", "Miller-Rabin", "概率保证"]
---

# A Miller-Rabin Test for Alignment

文章类比 Miller-Rabin 素性检验，提出为对齐测试设计可量化的概率性保证框架。

[阅读原文](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment)

## 内容

Most current alignment tests have the following shape:

1. Choose a set of inputs that seem like they might elicit misaligned behavior.
2. Feed them to the model.
3. Check whether the model’s outputs or internals show signs of misaligned behavior.

But models that look aligned under testing can still take misaligned actions in untested situations.[[1]](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment#fn-dz5iz8B4Y8syBHCaW-1) What we need is a formal guarantee: knowing that a misaligned model is very unlikely to pass our suite of tests, in a quantifiable way.

## Probabilistic Primality Testing

The idea is the same as that of probabilistic primality testing. You can determine whether a number  is prime by checking all possible divisors up to . But this becomes impractical for large . Likewise, checking a model’s behavior on every possible input is not feasible in practice. Is there a way to carefully design tests that can give us rigorous guarantees without exhaustive checking?

Randomization gives us a tool for this. Randomized primality tests like Miller-Rabin or Solovay-Strassen create a sequence of carefully chosen random tests for . If  fails any of these tests, it is guaranteed to not be a prime. If it succeeds at a test, we don’t know whether it is a prime or not; composite numbers can get lucky and slip through. However, this becomes increasingly unlikely: for Miller-Rabin, the likelihood that a composite number passes  independently sampled tests is at most . What the guarantee says is that our tests are really good: If  is composite and we perform just a few tests on it, we are very certain that at least one of them will flag the fact that  is not prime. This guarantee is *substantially* better than what we would get from randomly checking divisors between 2 and ; with a smart choice of tests you can hence make the testing much more efficient.

What we want is the same kind of guarantee for the alignment of a model: a sequence of tests we can perform so that a misaligned model is very unlikely to pass all of them. Constructing the right sequence of tests and proving such a guarantee might be very hard. But LLMs are getting very good at math very quickly and we could delegate this work to them.

## The Theorem We Want

We have models  and , with  being very capable at math and  being the model we want to evaluate and which was trained with a known training process.  might be different from  and more capable at math, but ideally we want .

Our goal is to construct tests for a specified property, together with a proof that a model violating that property has only a small probability of passing. The property would be a mathematical formalization of something we care about for alignment.[[2]](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment#fn-dz5iz8B4Y8syBHCaW-2)

The shape of the theorem would be as follows:

* Let  be a model trained with training process
* Assumptions about  such as the pretraining distribution, the type and order of RL tasks, …
* Assumptions about  such as about its architecture, the output sampling mechanism, …
* Passing criteria for ’s (internal or output) behavior on a set of inputs that was constructed in a certain way
* Passing criteria for ’s weights
* A small upper bound on the probability that a model produced by  passes all the criteria despite violating the specified property. This probability is over the training process and all randomness in the testing procedure, including input selection and output sampling.

Instead of defining passing criteria just for  and samples of ’s behavior, we could also define such criteria for the weights and behavior of checkpoints along the training trajectory of .

Importantly, this theorem is a guarantee about the ability of the tests to catch a model that violates the alignment property. It does not, by itself, give the probability that a model violates the property conditional on having passed.

The human provides the property that we want to ensure.  provides:

* The assumptions about  and
* The tests and corresponding passing criteria
* The proof of the theorem

We require  to provide a formally checkable proof (for example in Lean), and assumptions and tests whose applicability to  and its training process can be independently checked. The resulting guarantee would then hold even if  were misaligned.[[3]](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment#fn-dz5iz8B4Y8syBHCaW-3)

## The Research Question

Under what tractable, independently checkable assumptions about a model and its training would a violation of an alignment-relevant property necessarily leave evidence that randomized tests can find? Could increasingly capable mathematical models help us discover those assumptions, tests, and proofs?

1. **[^](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment#fnref-dz5iz8B4Y8syBHCaW-1)**

   <https://www.lesswrong.com/posts/Zu5wmhtxJCfrXQY8H/our-most-aligned-model-yet>
2. **[^](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment#fnref-dz5iz8B4Y8syBHCaW-2)**

   We deliberately leave this vague; mathematically formalizing properties that ensure alignment with respect to certain values or goals is a hard problem in itself. A toy example would be to ensure that, for inputs drawn from a specified distribution, the probability of the model producing a particular string is at most .
3. **[^](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment#fnref-dz5iz8B4Y8syBHCaW-3)**

   A misaligned  could still obstruct the project by deliberately failing at the task it is given, though.

  
  
[Discuss](https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment#comments)
