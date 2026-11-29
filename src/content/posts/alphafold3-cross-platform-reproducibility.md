---
title: "Same Seed, Different Top Structure: AlphaFold 3 Across Hardware"
description: "A preprint finds that AlphaFold 3 can select another top-ranked sample across compute devices, even when inputs and random seed match."
excerpt: "The top-ranked choice changed in specific comparisons; most resulting structures remained geometrically close."
pubDate: "2026-11-29T10:00:00Z"
status: "published"
cover_card: "https://media.techmindhub.cc/posts/alphafold3-cross-platform-reproducibility-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/alphafold3-cross-platform-reproducibility-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/alphafold3-cross-platform-reproducibility-og-web-v1.jpg"
card_alt: "One conceptual protein ribbon casts subtly different selection shadows across two compute devices."
cover_alt: "Identical inputs and seeds follow two numerical execution paths; the selected sample may switch while geometry remains close."
canonical_id: "2026-11-29-alphafold3-cross-platform-reproducibility"
tags: ["HPC", "AlphaFold", "ScientificComputing", "Reproducibility", "TechMindHub"]
source_url: "https://arxiv.org/abs/2611.34462"
domain: "life-sciences"
topic: "Scientific reproducibility"
---

A random seed is often treated as a recipe for reproducing a model output. On heterogeneous compute, that recipe can be incomplete. In a [pre-registered AlphaFold 3 comparison](https://arxiv.org/abs/2611.34462), Lorenzo Pazienza held the input, model weights, settings and seeds constant while changing the execution device. The study asks a precise question: can numerical differences change which of several sampled structures is returned as the top prediction?

## A ranking can change before geometry does

The main experiment used **60 protein–ligand complexes and five seeds each**. Switching between TPU v5e and v6e changed the top-ranked sample in **54 of 300 predictions, or 18.0%**. Recompilation alone did not change the top sample on either TPU in this comparison. On NVIDIA L4, recompilation changed it in **7.3%** of 300 predictions. The broader study also includes A100, H100 and Intel Xeon comparisons, with smaller or follow-up arms for some pairs.

A changed ranking is not necessarily a changed scientific conclusion. The paper reports that the selected poses were often very close: the median distance between returned poses for the two TPU generations was **0.18 Å**. The classification of a pose as correct or incorrect changed in a smaller fraction of predictions. Near-tied candidate scores make a small numerical perturbation consequential for selection even when the actual coordinates barely move.

## What a reproducible run should record

Floating-point arithmetic, compiler choices and kernels can differ across platforms. A scheduler that moves one inference from a TPU to a GPU can therefore alter the returned top sample without changing the declared seed. The author recommends recording the compute device and inspecting near-tied samples. A tested higher-precision configuration brought the evaluated accelerators into near agreement, but precision has resource costs and does not establish a universal fix.

The finding is specific to the study's AlphaFold 3 setup and candidate-ranking behavior. It does not imply that every protein prediction is unstable or that different hardware always changes a biologically meaningful result. For scientific pipelines, the practical question is which outputs and decisions need bitwise repeatability, which need only scientific equivalence, and how both are documented.

Source: [cross-platform AlphaFold 3 preprint](https://arxiv.org/abs/2611.34462).
