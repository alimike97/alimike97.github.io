---
title: "Research"
weight: 2
description: "Research projects on adaptive reduced-order models, detonation engines and open-source simulation software."
---

# Research

High-fidelity simulations of detonations, shocks and flames are too slow to run many times in a design study. I develop reduced-order models that keep the important physics at a fraction of the cost, and tools that show when such models can be trusted.

## Self-adaptive reduced-order modeling for rotating detonation engines

University of Kansas\
Current research
{.meta}

A framework that switches between static and adaptive reduced-order models during a simulation, reaching about 16× speedup over the full-order model on a 2D rotating detonation engine. Selected for Aerospace America Year in Review 2026 by the AIAA Propellants and Combustion Technical Committee.

[Read preprint](https://arxiv.org/abs/2610.15944)

## Feature-guided sampling for convection-dominated flows

University of Kansas\
Published 2026
{.meta}

A sampling strategy for shocks and flame fronts, reaching 7× speedup over the full-order model on 1D shock, flame and detonation problems.

[Read paper](https://doi.org/10.1016/j.jcp.2025.114468)

## CompFlowLab

Open-source Python solver for compressible reacting flows\
Created and maintained by me
{.meta}

A 1D solver with several reduced-order model formulations, distributed on PyPI.

[View code](https://github.com/alimike97/CompFlowLab) · [Read paper](https://doi.org/10.1016/j.simpa.2026.100899)

## Silent failures in ML-driven simulations {#silent-failures}

URSSI Early-Career Fellowship\
Jul. 2026 to Dec. 2026
{.meta}

A diagnostic framework and benchmark suite for detecting when machine learning models and reduced-order models give unreliable results without warning, from 1D shock, detonation and combustion problems to 2D engine simulations. Funded by the Alfred P. Sloan Foundation and Code for Science & Society.

[View repository](https://github.com/alimike97/URSSI_Fellowship)

## History-aware adaptive reduced-order models

Collaboration with University of Michigan researchers\
Under review
{.meta}

Reduced-order models that use incremental singular value decomposition.

[Read preprint](https://arxiv.org/abs/2605.28684)
