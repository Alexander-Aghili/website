---
layout: page
title: "Topology-Adaptive MoE Routing"
description: "Fitting a pretrained mixture-of-experts model to the GPU cluster that serves it, without retraining. A frozen per-GPU router bias keeps tokens on fast links, raising throughput by about 10% on emulated two-server clusters and about 30% in simulation of eight H100 servers."
date: 2026-12-11
importance: -2
category: Computer Science and Mathematics Projects
img: assets/img/Thumbnails/ThumbnailMoERouting.jpg
redirect: ../assets/pdf/Topology_Adaptive_MoE_Routing/Topology_Adaptive_MoE_Routing_Report.pdf
external_links:
  - label: "Main Report"
    url: assets/pdf/Topology_Adaptive_MoE_Routing/Topology_Adaptive_MoE_Routing_Report.pdf
  - label: "Slides (PDF)"
    url: assets/pdf/Topology_Adaptive_MoE_Routing/Topology_Adaptive_MoE_Routing_Slides.pdf
  - label: "Slides (PPTX)"
    url: assets/pdf/Topology_Adaptive_MoE_Routing/Topology_Adaptive_MoE_Routing_Slides.pptx
  - label: "Code"
    url: https://github.com/lbyng/TAMR
---

This was a team project for Computing at Scale, a graduate course at Harvard taught by H.T. Kung, with Linus Habetha, Ola Tangen Kulseng and Boyang Li. Large mixture-of-experts models are served with expert parallelism, and in every layer each GPU sends its tokens to the GPUs that hold their chosen experts. Links inside a server are roughly ten times faster than links between servers, but a pretrained router ignores this and spreads each GPU's traffic evenly, so half or more of it crosses the slow links.

We fit a trained model to its cluster without changing its weights. A one-time measurement of the cost between every pair of GPUs gives a target dispatch pattern, expert placement sets how much traffic each GPU receives, and a small frozen bias on the router scores, different on every GPU, sets where each GPU sends. A single parameter trades accuracy for speed.

On OLMoE-1B-7B served on four A100 GPUs with emulated multi-server topologies, the method raises throughput by about 10% on two-server clusters for under 5% higher perplexity. An ASTRA-sim model calibrated on these runs predicts about 30% on eight H100 servers and traces the gain to tokens kept inside their server. A second model, Qwen3-30B-A3B, shows nearly the same perplexity cost of the bias, and on that cluster a node-limited routing baseline from DeepSeek gave a better trade-off.

_Cover image shows, for 32 simulated H100 GPUs in four servers, the measured link cost, the target dispatch pattern, where expert visits go under ordinary expert parallelism, and where they go with the bias._
