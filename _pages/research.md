---
layout: page
permalink: /research/
title: research
description: >-
  Summary of my research.
nav: true
nav_order: 2
---

## Overview

Optimization underpins many of society's most pressing challenges, from decarbonizing energy systems to allocating scarce medical resources. These problems are often NP-hard and difficult to solve at scale. I use data and machine learning (ML) to improve optimization, decision-making, and algorithm design, and study the algorithmic capabilities of large language models (LLMs). I also study learning in markets and mechanism design, where strategic incentives shape decision-making.

## Trustworthy artificial intelligence for discrete optimization

Artificial intelligence (AI) can be used to formulate and solve discrete optimization problems, but learned components can introduce failure modes that violate the guarantees that make traditional solvers trustworthy, such as feasibility and optimality. My research develops AI methods that speed up large-scale discrete optimization while preserving these guarantees.  

**Representative work:**
- AI is increasingly used to customize the optimization model provided to a solver, since a problem can be formulated in many ways, some faster to solve than others. [“FLARE”](https://arxiv.org/abs/2608.25220) (Robbins et al., NeurIPS’26) combines LLMs with the Lean theorem prover to check whether a customized model still faithfully represents the original problem. The work also provides the FormulationBench benchmark.
  {: style="margin-bottom: 0.25rem;"}

  [Project](https://flare.henryrobbins.com/) · [Code](https://github.com/henryrobbins/flare) · [Data](https://formulation-bench.henryrobbins.com/en/latest/user_guide/download.html) · [Slides](https://vitercik.github.io/assets/pdf/CS300_26.pdf)

## Algorithmic reasoning in AI systems
LLMs are increasingly used to perform high-stakes tasks such as planning, scheduling, and resource allocation. My research aims to analyze when, how, and why these systems can perform reliable multi-step reasoning, especially on complex combinatorial inputs.  

**Representative work:**
- [“Can LLMs Reason Structurally?”](https://arxiv.org/abs/2505.24069) (He et al., ICML’26) evaluates models’ abilities to perform operations involving order, connectivity, and hierarchy through the lens of data structures. Automated task generation and scoring enable model and reasoning comparisons across operations and task lengths.
  {: style="margin-bottom: 0.25rem;"}

  [Code](https://github.com/dransyhe/DSR-Bench) · [Data](https://huggingface.co/collections/vitercik-lab/dsr-bench) · [Slides](https://vitercik.github.io/assets/pdf/dsr_bench.pdf)

- [“Compositional Reasoning in Language Models under Reinforcement Learning Post-Training”](https://arxiv.org/abs/2609.19465) (He et al., NeurIPS’26) studies how reinforcement learning affects models’ ability to combine learned skills. Our experiments on data-structure tasks reveal that training on individual skills transfers poorly to composed tasks, while transfer in the other direction is stronger.

## Learning-theoretic foundations of algorithm design
ML has strong potential in algorithm design, but it can also introduce risks: an algorithm that performs well on historical data may not generalize, and predictions about future inputs may be erroneous. I develop learning-theoretic methods that quantify these risks and characterize when and how data can be used reliably in algorithm design.  

**Representative work:**
- [“Algorithms with Calibrated Machine Learning Predictions”](https://arxiv.org/abs/2502.02861) (Shen et al., ICML’25) examines how algorithms can use calibrated predictions to adapt to uncertainty about their inputs.
  {: style="margin-bottom: 0.25rem;"}

  [Slides](https://vitercik.github.io/assets/pdf/WALE26.pdf)

## Learning in markets and mechanisms
Optimization algorithms are often core components of broader decision-making pipelines, where the consequences of algorithmic choices unfold in complex economic contexts. This thrust of my research focuses on mechanism design, which develops algorithms to guide groups of agents towards desired outcomes despite uncertainty and strategic incentives.  

**Representative work:**
- [“Leveraging Reviews: Learning to Price with Buyer and Seller Uncertainty”](https://arxiv.org/abs/2302.09700) (Guo et al., OR’26, EC’23) develops pricing mechanisms when both sides of a market are learning from reviews: buyers use reviews to learn their values while the seller learns about demand.
  {: style="margin-bottom: 0.25rem;"}

  [Slides](https://vitercik.github.io/assets/pdf/UMass.pdf) · [Video](https://www.youtube.com/watch?v=1U8ONoB65os)
