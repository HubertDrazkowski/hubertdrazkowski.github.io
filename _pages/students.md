---
layout: page
title: Students
permalink: /students/
nav: true
nav_order: 4
---

#### Prospective students
- [Supervision Letter](/assets/pdf/SupervisorLetter.pdf) (for those interested in doing a MSc or BSc project together)

#### Teaching
Online and Reinforcement Learning (materials ... in progress)

#### Students
Christina Angela Ghandforoush, "Inverse Belief: Explaining Nonstationary Decision Makers" (BSc Thesis in Machine Learning and Data Science, 2026)

<details>
  <summary style="cursor: pointer; color: var(--global-theme-color);">Abstract</summary>
  <p>
    Understanding how agents make decisions from their observed behavior alone is important for transparency, accountability, and alignment. In many high-stakes settings, we observe only contexts or states and chosen actions, while the internal reward driving behavior is unavailable. Most approaches to infer the agent's behaviour assume stationarity of the decision-making process, even though many real-world decision-makers change their modus operandi over time. Recent work on inverse belief highlights this gap using evolving clinical practice as a motivating example \parencite{huyuk2022inverse}. 

    This thesis studies inverse belief learning for non-stationary sequential decision-makers. Unlike inverse reinforcement learning, which typically aims to infer a reward function explaining approximately optimal stationary behavior, the goal here is to recover how an agent’s beliefs about the environment evolve from offline behavioral data. The inverse belief framework formalizes the recovery of a true environment parameter and a time-varying belief trajectory from context-action logs in the single-trajectory contextual bandit setting. \cite{huyuk2022inverse} proposes a solution to this inference problem in the form of MCMC. We extend their study in two ways. 
    
    First, we propose a scalable variational inference estimator based on a VAE architecture as an alternative to existing approaches based on MCMC. We investigate both approaches with particular emphasis on empirical evaluation of performance, computational efficiency, and sensitivity to modeling assumptions. The results demonstrate the trade-off between computational efficiency and accuracy, with the VAE-based estimator being much faster than MCMC but achieving slightly lower inference accuracy. Second, we explore an extension of the problem from contextual bandits to Markov decision processes, a generalization that the original contextual bandit formulation explicitly leaves for future work. We adapt both the MCMC and VAE-based estimators to this environment. Our results indicate that this extension introduces significant challenges.
    
    The resulting methods and their empirical evaluation are intended to support interpretable analysis of changing decision policies in domains such as healthcare and AI systems undergoing training or alignment.
  </p>
</details>

<br>

Daryna Nedilko, "Generalized Proximal Variables Selection" (MSc Thesis in Statistics, 2026)

<details>
  <summary style="cursor: pointer; color: var(--global-theme-color);">Abstract</summary>
  <p>
    When can we jointly identify the causal effects of multiple treatments in the presence of multiple unobserved confounders, using observed variables as proxies? Proximal causal inference provides a framework for addressing unobserved confounding by exploiting information contained in treatment- and outcome-side proxies through a so-called bridge function that depends only on observed variables. However, existing proximal exclusion restrictions may considerably limit the selection of suitable proxies when multiple treatments share unobserved causes. In this thesis, we investigate this problem in the context of linear structural causal models with mutually independent, zero-mean, unit-variance error terms. We first explore identifiability in the single-treatment case and subsequently extend the analysis to multiple treatments and multiple independent unobserved causes. We propose two generalisations of the existing proximal exclusion criteria. The first considers treatments and proxies jointly within an outcome bridge formulation. The second, inspired by the graphical criteria for generalised instrumental variables proposed by Brito and Pearl \cite{BritoPearlGeneralizedIVs}, allows for proxy-specific adjustment sets under joint Gaussianity. We investigate the conditions under which the resulting systems of linear equations identify the direct causal effects of the treatments.
  </p>
</details>


