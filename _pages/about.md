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

I work on **post-training of large language models**. My background is in the statistical physics of learning, and I use it to understand what post-training does to a model.

### Research in industry

As an **Applied Scientist Intern at Amazon** (Bellevue, WA, Jun–Sep 2026), I **post-trained LLMs with supervised fine-tuning (SFT) and reinforcement learning** for multilingual and cross-cultural alignment. I studied how post-training objectives and data affect a model's consistency and robustness across languages and under distribution shift. A paper from this work is under review (ACL Rolling Review).

### Research in academia (Ph.D.)

In my Ph.D. I build **predictive theories of how neural networks learn**, and check them against large-scale simulations.

- **Generalization beyond overfitting.** My recent *Physical Review Letters* paper uses dynamical mean-field theory to explain why overparameterized models keep generalizing after they fit their training data, and identifies the transition where this begins ([arXiv:2607.04135](https://arxiv.org/abs/2607.04135)).
- **Learning new tasks without losing old ones.** I developed a Bayesian framework for continual learning that predicts when prior knowledge is kept, transferred or overwritten ([PRE 2023](/publication/2023-7-28-VCL-number-3)).
- **Credit assignment and representations.** Earlier work explains which parameters drive a network's decisions and how hierarchical representations form ([PRL 2020](/publication/2020-10-06-CAP-number-1), [PRR 2023](/publication/2023-4-11-SUV-number-4)).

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
