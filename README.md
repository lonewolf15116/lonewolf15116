# Hi, I'm Mahesh Reddy Pagadala 👋

AI engineer and independent ML systems researcher · MSc Artificial Intelligence, Aston University

My work focuses on efficient deep learning, reproducible evaluation, memory-constrained execution and numerical correctness in training runtimes.

[Portfolio](https://lonewolf15116.github.io/) · [LinkedIn](https://www.linkedin.com/in/mahesh-reddy-pagadala) · [arXiv author search](https://arxiv.org/search/?searchtype=author&query=Pagadala%2C+M+R)

## Research philosophy: Steady Aim Loop (SAL V4)

> Hold the goal steady; let evidence change the route.

SAL V4 is my flagship research and engineering philosophy: master a validated mechanism through deliberate practice, strategic precision and repeatable verification rather than proliferating untested approaches.

**Aim → Protect → Prepare → Diagnose → Challenge → Reframe → Orchestrate → Test → Decide → Compound**

Correctness before optimality. Reliability before expansion. Evidence before adaptation. Precision before frequency. Every cycle should leave behind stronger capabilities, even when a hypothesis fails.

[Read the complete SAL V4 framework](STEADY_AIM_LOOP.md).

## Open-source contributions

- **PyTorch runtime correctness (December 2026)** — independently reproduced an existing SAC–Inductor silent corruption defect on Windows CPU (PyTorch 2.15.0). Compiled and ordinary checkpointing controls passed; SAC produced incorrect input and weight gradients despite correct forward output. [Cache reproduction](https://github.com/pytorch/pytorch/issues/201158#issuecomment-7638482830) · [Gradient diagnostics](https://github.com/pytorch/pytorch/issues/201158#issuecomment-7639491247). Issue contributions, not a merged patch.

## Selected research

- [DTR regime switching](https://github.com/lonewolf15116/dtr-regime-switching) — deterministic feasibility inversion and recomputation overhead in simulator traces ([preprint](https://arxiv.org/abs/2609.31250)).
- [DTR stability](https://github.com/lonewolf15116/dtr-stability) — audited simulator follow-up with confirmed feasibility holes on ResNet-32, InceptionV4 and U-Net; no real-GPU claim.
- [Adaptive halting in looped language models](https://github.com/lonewolf15116/lookahead-halting) — frozen Ouro-1.4B evaluation of operating-point selection rules, with numerical audit and explicit reproducibility boundaries ([preprint](https://arxiv.org/abs/2611.02333)).
- [GA vs random search HPO](https://github.com/lonewolf15116/ga-vs-random-search-hpo) — budget-matched MSc dissertation experiments.

## Publications

Five sole-authored arXiv preprints (not peer-reviewed acceptance):

- [When Zero Is Competitive: A Descriptive Pilot of Transformer and Gate-Graph Surrogates on Random-Angle Quantum Circuits](https://arxiv.org/abs/2611.19985)
- [When Does Adaptive Halting Win? Selection Rules Matter in Looped Language Models](https://arxiv.org/abs/2611.02333)
- [When More Memory Fails: Hidden Feasibility Holes in Dynamic Tensor Rematerialization](https://arxiv.org/abs/2610.14369)
- [History, Adaptation, and Hidden Gain: Two Prospective Tests of Learned Predictive Control in a Synthetic Neural Population](https://arxiv.org/abs/2610.14368)
- [Deterministic Regime Switching and Feasibility Inversion in Dynamic Tensor Rematerialization](https://arxiv.org/abs/2609.31250)

Earlier co-authored conference paper: *Intuitive Voice Controlled Robot for Obstacle, Smoke and Fire Detection for Physically Challenged People*, IEEE ICOEI 2020.

## Selected engineering projects

- [Veridex](https://veridex.fyi) — concurrent LLM strategy critique.
- [PaperTrail](https://github.com/lonewolf15116/papertrail) — evidence-grounded retrieval evaluation and CI gates.

## Tech

Python · PyTorch · NumPy · FastAPI · TypeScript · React · Git · CI · Windows/Linux

Open to UK AI/ML engineering, research engineering and funded PhD opportunities.

*Updated 25 December 2026. Preprints are not peer-reviewed acceptance; diagnostic contributions are not original bug discovery or merged fixes.*
