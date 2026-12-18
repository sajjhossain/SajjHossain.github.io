---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
description: Ongoing and completed research in natural language processing, large language models, and reliable AI.
---

<link rel="stylesheet" href="{{ '/assets/css/academic.css' | relative_url }}">

My research focuses on developing reliable and efficient AI systems for real-world applications, particularly in natural language processing. My work at Prairie View A&M University includes USDOT-funded transportation safety research and DoD-funded clinical NLP research. See [Experience](/experience/) for additional institutional and research context.

## Ongoing Research

### FactorLens: Reliable Human-in-the-Loop NLP for Crash Narrative Analysis

**USDOT-funded research · August 2024–Present · Master's thesis**

This research investigates how natural language processing can identify additional crash contributing factors from police narratives. My work combines domain-adapted multi-label classification, annotation quality auditing, uncertainty-guided human review, and AI-assisted analyst decision support.

I developed an end-to-end prototype that integrates model predictions into an analyst-facing review workflow while accounting for privacy, precision, and workload constraints.

[Prototype Demo](https://drive.google.com/file/d/1gTtmvJE8exkrUC4wo8LNqSLNB2Nc1VmQ/view) · [Related Publications](/publications/)

### Term2Answer: A Controlled Study of Inference-Time Domain Support in Small Language Models

**Manuscript under review**

This research examines the relationship between domain knowledge and classification decisions in small language models. Through controlled experiments, I investigate why improved terminology recognition does not necessarily translate into better downstream classification performance.

### When Definitions Change: Learning from Semantic Revisions in Text Classification

**Manuscript in preparation**

This research explores how text classification models can adapt when label definitions and classification criteria evolve. The broader goal is to better understand semantic revisions and develop reliable approaches for updating model predictions under changing requirements.

## Completed Research

### SemSOAP: Efficient Clinical SOAP-Note Generation — IEEE ICSC 2027

**DoD-funded research · May 2026–October 2026**

Adapted locally deployed small language models using QLoRA and quantization for structured clinical documentation. The research examines trade-offs between semantic quality, computational efficiency, and model evaluation. Peak inference memory was reduced by 63% while maintaining output quality in the reported experiments.

### Human-in-the-Loop Annotation Auditing — LAW @ ACL 2026

Developed an uncertainty-guided annotation framework and review tool for high-stakes crash narratives. The study identified 49.4% disagreement between structured and narrative labels across 9,387 crash reports.

[Original Paper](https://doi.org/10.18653/v1/2026.law-main.18)

### Lightweight Domain-Adapted NLP — FLAIRS-39, 2026

Developed efficient NLP models for multi-label crash narrative classification under extreme class imbalance. The proposed approach achieved 72.05% exact-match accuracy with fewer than three million parameters.

[Original Paper](https://doi.org/10.32473/flairs.39.1.141831)

### Manufacturing Modeling and Optimization — 2023

Applied statistical modeling, artificial neural networks, genetic algorithms, and particle swarm optimization to predict and optimize surface roughness and cutting-zone temperature in manufacturing processes.

See my [publications](/publications/) for the complete list of research outputs.

## Future Research Directions

I am interested in advancing reliable natural language processing and large language models, with particular emphasis on reliable reasoning, robust generalization, model interpretability, and evaluation. My long-term goal is to develop AI systems that remain dependable when domain knowledge, data distributions, and task requirements change.
