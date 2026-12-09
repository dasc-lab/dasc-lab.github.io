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
abstract: "Many robotic decision-making problems can be naturally formulated as combinatorial optimization problems. One prominent example is heterogeneous multi-robot coalition formation and scheduling, which is NP-hard in general but must often be solved within seconds to respond to changing conditions. Denoising diffusion-based methods have recently emerged as powerful tools for combinatorial optimization. However, existing methods rely on offline training, which may limit their adaptability to changing environments, especially those not encountered during training. To this end, we propose Discrete Model-Based Diffusion (Discrete MBD), a training-free SBO method that directly optimizes discrete variables by approximating categorical reverse transition distributions through Monte Carlo sampling. We establish a finite-step lower bound on the probability of finding a global minimizer and show that this bound converges to one as the number of denoising steps increases. Extensive experiments on generic integer programs and heterogeneous multi-robot coalition formation and scheduling problems demonstrate that Discrete MBD outperforms SBO baselines in nearly all settings while achieving solution quality competitive with that of mixed-integer programming and reinforcement learning methods at a fraction of their computational cost."
bib:
---
