---
layout: page
title: "Mixed-Energy Etching of SiO₂ with an Equivariant MLIP"
description: "Molecular dynamics of fast and slow fluorocarbon ions etching glass, run with a neural-network potential distilled into a fast equivariant model. Mixtures of ion energies etch up to about twice as fast as averaging predicts."
date: 2026-12-10
importance: -1
category: Computer Science and Mathematics Projects
img: assets/img/Thumbnails/ThumbnailEtching.jpg
redirect: ../assets/pdf/Mixed_Energy_Etching/Mixed_Energy_Etching_Report.pdf
external_links:
  - label: "Main Report"
    url: assets/pdf/Mixed_Energy_Etching/Mixed_Energy_Etching_Report.pdf
  - label: "Slides (PDF)"
    url: assets/pdf/Mixed_Energy_Etching/Mixed_Energy_Etching_Slides.pdf
  - label: "Slides (PPTX)"
    url: assets/pdf/Mixed_Energy_Etching/Mixed_Energy_Etching_Slides.pptx
---

This was my final project for AP275, a graduate course in computational materials science. A plasma etch tool never strikes the wafer with ions of a single energy, yet the simulators used to design etch processes treat each energy separately and average the results. I tested that assumption for fluorocarbon etching of SiO₂ by following tens of thousands of sequential ion impacts with molecular dynamics.

A published Behler–Parrinello potential was too slow for the task, so I distilled it on-policy into NequIP-OAM-S, a pre-trained equivariant model, without any new DFT data. The student matches the teacher's accuracy against fresh PBE calculations and runs about 60 times faster.

The simulations show that averaging fails. Mixtures of fast and slow ions remove up to about twice as much silicon as predicted, because slow ions become effective etchants on a surface that fast ions keep fluorinated and open. The surface carries this memory in its carbon content, and a one-variable model that tracks it predicts most held-out arrival sequences. Coupled-cluster calculations trace the potential's low-energy over-etch to how easily it releases surface carbon, so the computed synergy is probably an overestimate, but a synergy is also seen in two-peak plasma experiments.

_Cover image shows the top of the 4×4 nm SiO₂ surface after mixtures with 10, 25 and 50% fast ions and after slow ions alone, where a carbon film (black) has closed over the surface (Si tan, O red, F green)._
