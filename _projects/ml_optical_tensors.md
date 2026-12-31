---
layout: page
title: "Machine Learning for Molecular Optical Tensors"
description: Symmetry-adapted kernel and neural-network models for predicting polarizabilities and hyperpolarizabilities in condensed phases.
img: assets/img/publication_preview/Ramos2026Solvent.jpg
importance: 2
category: research
related_publications: true
---

**Host institution:** Theoretical Chemistry Lab & Namur Institute of Structured Matter (NISM), University of Namur, Belgium

**Role:** Postdoctoral Researcher (University of Namur)

**Collaboration:** Institut Lumière Matière, Université de Lyon

### Overview

Conventional multiscale optical simulations require evaluating quantum chemical response properties across thousands of thermally sampled configurations, which limits both system size and statistical convergence. This research line develops machine-learning (ML) models capable of predicting polarizability and first hyperpolarizability tensors for molecules embedded in explicit liquid environments.

### Key findings & open-source software

- Developed and benchmarked kernel-based and neural-network approaches for predicting the first hyperpolarizability of water molecules embedded in explicit liquid water: symmetry-adapted kernel models achieve high accuracy in low-data regimes ($R^2 > 0.97$ with 1,000 configurations), while neural networks scale smoothly to 120,000 configurations ($R^2 > 0.998$) {% cite Ramos2026ML %}.
- Investigated how different solvent approximations affect the learnability of optical response tensors in embedded 5-water clusters, showing that multiscale kernel representations that separately encode target (QC) and embedding (MM) regions outperform single-descriptor models {% cite Ramos2026Solvent %}.
- Companion open-source implementations are publicly available on UNamur GitLab: [multiscale_krr](https://gitlab.unamur.be/tarciusnramos/multiscale_krr) and [sa-gprt](https://gitlab.unamur.be/tarciusnramos/sa-gprt).
