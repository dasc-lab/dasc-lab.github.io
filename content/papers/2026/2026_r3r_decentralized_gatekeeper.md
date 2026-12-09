---
layout: papers
# specify the title of the paper
title:  "R3R: Decentralized Multi-Agent Collision Avoidance with Infinite-Horizon Safety"
# specify the date it was published
date: 2026-05-26
# list the authors. if a "/people/id" page exists for the person, it will be linked. If not, the author's name is printed exactly as you typed it.
authors:
    - marshallvielmetti
    - devanshagrawal
    - dimitrapanagou
# give the main figure location, relative to /static/
image: /images/2026_r3r_decentralized.png
# specify the conference or journal that it was published in
venue: "IEEE ACC 2026"
# funding project (matches `key` in /content/projects/)
funding: CAAMS
# link to project page (optional)
projectpage: https://tmvlab.com/publications/r3r/
# link to publisher site (optional)
link: https://ieeexplore.ieee.org/document/11615773
# link to arxiv (optional)
arxiv: https://arxiv.org/abs/2510.06436
# link to github (optional)
code: https://github.com/MarshallVielmetti/r3r_decentralized_gatekeeper
# link to video (optional)
video: 
# link to pdf (optional)
pdf: https://arxiv.org/pdf/2510.06436
# abstract
abstract: >-
  R3R is a decentralized and asynchronous motion planning framework that guarantees infinite-horizon safety for nonlinear agents with range-limited communication.
  It combines gatekeeper with R-Boundedness, a geometric constraint that bounds the planning radius as a function of the communication radius so that each agent can certify safety using local information.
  The guarantees hold in time-varying networks as agents asynchronously join and replan.
  Simulations with up to 128 Dubins vehicles illustrate safety in dense, obstacle-rich scenarios.
  The computational complexity depends on local agent density and is independent of the total number of agents.
bib:
---
