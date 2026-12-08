---
permalink: /
title: "Chan Li"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

## About me

I am a fourth-year Ph.D. candidate in the **Department of Physics** at the [**University of California, San Diego**](https://physics.ucsd.edu/), advised by [**Prof. Nigel Goldenfeld**](https://guava.physics.ucsd.edu/~nigel/), and I expect to graduate in **June 2027**.

I build and study **post-training for large language models** (SFT, RL, reward design), bringing a physicist's approach: find what really drives model behavior, so training becomes predictable instead of trial and error.

### Research in industry

As an **Applied Scientist Intern at Amazon** (Bellevue, WA, Jun–Sep 2026), I **post-trained LLMs with supervised fine-tuning (SFT) and reinforcement learning** for multilingual and cross-cultural alignment. I studied how post-training objectives and data affect a model's consistency and robustness across languages and under distribution shift. A paper from this work is under review (ACL Rolling Review).

### Research in academia (Ph.D.)

In my Ph.D. I study **how neural networks learn**, the same kind of system behind today's large language models. I look for simple rules that explain and predict their behavior, so that building large models can rely less on trial and error.

- **Why large models don't just memorize.** LLMs have far more parameters than they need to memorize their training data, yet they still work well on new inputs. My *Physical Review Letters* paper explains why: once a neural network is large enough to fit all of its training data, the way it trains changes, and this change is what lets it keep generalizing. This helps explain when adding parameters or data makes a model better, and when it makes it worse ([arXiv:2607.04135](https://arxiv.org/abs/2607.04135)).
- **Predicting large models from small ones.** I am showing that many training settings, such as model size, amount of data, noise and regularization, combine into a few key quantities. Networks that share these quantities learn in the same way, even if they differ in size. This points to predicting how an expensive large model will train from cheap small experiments (in preparation).
- **Learning new skills without forgetting old ones.** When a trained network learns a new task, it often loses what it already knew, a central problem when fine-tuning LLMs. I developed a method that lets a network learn tasks one after another while keeping the connections that earlier tasks depend on ([PRE 2023](/publication/2023-7-28-VCL-number-3)).
- **Which parts of a network do the work.** I showed that only some connections in a trained network matter for its decisions, many can be removed, and what it learns can be described by a few simple patterns ([PRL 2020](/publication/2020-10-06-CAP-number-1), [PRR 2023](/publication/2023-4-11-SUV-number-4)). This kind of understanding helps make models smaller, cheaper and easier to interpret.
- **Language learning with brain-like rules.** I built a language model that learns with simple, local rules inspired by the brain, and found that, like LLMs, it keeps improving as it sees more data ([PRE 2024](/publication/2024-4-12-PCM-number-5)).

My work has appeared in *Physical Review Letters*, *Physical Review E* and *Physical Review Research*.

### What I bring from academia to industry

Post-training is still largely driven by trial and error: a recipe works on one model and fails on the next, and a run collapses or forgets abilities without warning. A theory-trained researcher can shorten that loop.

- **Knowing which variables matter.** Physics teaches you to reduce a system with many settings to the few combinations that control its behavior. In post-training, that means finding which choices of data, objective and scale actually drive the result, so fewer runs are spent on settings that do not matter.
- **Predicting before running.** I work with scaling laws and phase transitions, sharp points where training behavior changes. The same view helps anticipate when RL training becomes unstable, when a model starts to overfit its reward or data, and how results will change with model size.
- **Diagnosing forgetting.** Gaining new behavior without losing existing ability is the central trade-off of post-training, and it is the problem my continual-learning research addresses directly.
- **Turning observations into mechanisms.** Rather than stopping at "this recipe works," I look for why it works, which makes the result transferable to the next model.

> **I am looking for full-time roles in LLM post-training** (fine-tuning, RLHF / RL from feedback, evaluation) starting in 2027.

## News

- **2026**: My paper on why overparameterized models keep generalizing after they fit their training data was accepted in *Physical Review Letters* ([arXiv:2607.04135](https://arxiv.org/abs/2607.04135), [code](https://github.com/Chan-Li/broken-ergodicity-double-descent)).
- **Jun–Sep 2026**: Applied Scientist Intern at **Amazon**, post-training LLMs with SFT and RL; paper under review at ACL Rolling Review.
- **Mar 2025**: Talk at the APS March Meeting on double descent as a phase transition.

## Background

Before UC San Diego I worked in the [PMI Lab](https://www.labxing.com/hphuang2018) at [**Sun Yat-sen University**](https://www.sysu.edu.cn/sysuen/) with [**Prof. Haiping Huang**](https://www.labxing.com/files/lab_data/368-1651116724-TsDPO0az.pdf) on statistical-physics theories of learning: credit assignment, emergent representations, continual learning and predictive coding. I received my **M.S. in Theoretical Physics** (2023) and **B.S. in Optoelectronic Information Science and Engineering** (2020) from Sun Yat-sen University.

---

## [CV (PDF)](/files/CL_cv.pdf)

## Contact

[chan.li.physics@gmail.com](mailto:chan.li.physics@gmail.com) (personal) · [chanli@ucsd.edu](mailto:chanli@ucsd.edu) (UCSD) · [LinkedIn](https://www.linkedin.com/in/chan-li-a062aa283/) · [GitHub](https://github.com/Chan-Li)
