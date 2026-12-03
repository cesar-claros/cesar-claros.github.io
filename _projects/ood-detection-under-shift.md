---
layout: page
title: Out-of-distribution detection under distribution shift
description: Which OOD detectors are competitive varies with the learned representation. A systematic benchmark across CNN and ViT backbones, training paradigms, and shift regimes, plus worst-case calibration error bounds.
importance: 1
related_publications: true
---

Confidence scoring functions (CSFs) for out-of-distribution (OOD) detection are usually compared on a fixed backbone, which hides how much their ranking changes with the representation. In {% cite claros2026systematic %} we benchmark CSFs across CNN and ViT backbones, several training paradigms, four source datasets (CIFAR-10, CIFAR-100, SuperCIFAR-100, TinyImageNet), and OOD sets grouped into near, mid, and far regimes by CLIP-derived semantic distance. A rank-based pipeline of Friedman and Conover tests identifies top cliques of statistically indistinguishable winners under AURC and AUGRC.

The main finding is that the family of competitive CSFs correlates with characteristics of the learned representation. We use Neural Collapse (NC) metrics of the last-layer representation to interpret the ranking shifts. Prototype- and boundary-aware scores become stronger when the representation is more collapsed and better aligned with the classifier weights, while weaker-collapse regimes favor gradient- and manifold-based scores. Building on this, we propose a PCA-based projection-filtering procedure that improves detector performance, and an approach that predicts a classifier's competitive detector shortlist from its NC measurements alone, without OOD data for that classifier and without knowledge of the shift.

A companion workshop paper {% cite claros2026bounding %} bounds the worst-case calibration error of OOD detectors under distribution shift.

Code: [cesar-claros/ood_systematic](https://github.com/cesar-claros/ood_systematic).
