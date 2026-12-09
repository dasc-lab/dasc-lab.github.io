---
layout: papers
# specify the title of the paper
title:  "Discrete Model-Based Diffusion for Combinatorial Optimization in Multi-Robot Task Allocation"
# specify the date it was published
date: 2026-11-11
# list the authors. if a "/people/id" page exists for the person, it will be linked. If not, the author's name is printed exactly as you typed it.
authors:
    - haejoonl
    - marshallvielmetti
    - xinyiwang
    - dimitrapanagou
# give the main figure location, relative to /static/
image: /images/2026-discrete-mbd.gif
# specify the conference or journal that it was published in
venue: "Under Review, 2026"
# link to project page (optional)
projectpage: https://joonlee16.github.io/discrete-mbd.github.io/
# link to publisher site (optional)
link: 
# link to arxiv (optional)
arxiv: https://arxiv.org/abs/2611.13382
# link to github (optional)
code: https://github.com/joonlee16/discrete-mbd
demo: https://joonlee16.github.io/playground/discrete-mbd
# link to video (optional)
video: 
# link to pdf (optional)
pdf: https://arxiv.org/pdf/2611.13382
# abstract
abstract: >-
  Multi-robot task allocation often requires solving NP-hard combinatorial optimization problems within seconds.
  Model-Based Diffusion can solve continuous optimization problems without training, while existing diffusion-based combinatorial solvers rely on offline training.
  Discrete Model-Based Diffusion extends the training-free approach to discrete variables by using Monte Carlo samples to approximate categorical transitions during denoising.
  We derive a finite-step lower bound on the probability of finding a global minimizer and show that it approaches one as the number of denoising steps grows.
  In experiments on integer programs and heterogeneous multi-robot coalition formation and scheduling, the method improves on sampling-based baselines in nearly all settings and achieves solution quality comparable to mixed-integer programming and reinforcement learning at lower computational cost.
bib:
---
