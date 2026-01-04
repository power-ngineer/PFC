# PFC — Project README

Project description
This project implements a single-phase Power Factor Correction (PFC) circuit using nested voltage and current control loops to produce a 400 V DC output.

This repository contains Simulink models and generated simulation artifacts. The initial draft below has been updated with the confirmations you provided.

**Quick inventory**
- **Simulink models:** [Sample.slx](Sample.slx), [Sample2021.slx](Sample2021.slx), [untitled.slx](untitled.slx)
- **Project metadata / build artifacts:** `slprj/` (Simulink project/build artifacts and simulation caches)
- **Images/diagrams:** [Circuit.PNG](Circuit.PNG), [Controller.PNG](Controller.PNG), [figure1.jpg](figure1.jpg), [Figure 2.jpg](Figure%202.jpg)

**Notable files and folders**
- [Sample.slx](Sample.slx) — possible main model (please confirm)
- [Sample2021.slx](Sample2021.slx)
- [untitled.slx](untitled.slx)
- `slprj/_sfprj/` — S-Function and generated-run artifacts
- `slprj/_jitprj/` — JIT-related artifacts
- `slprj/sim/varcache/` — cached simulation variable info and checksums (varInfo.mat, checksumOfCache.mat, simulink_cache.xml)

What I derived from contents:
- There is an `Experiment_1_BLDC_commutation_r2019a` folder under `slprj/_sfprj/`, which aligns with your confirmation that MATLAB/Simulink R2019a was used to produce artifacts.

Usage and development notes (draft)
-- Prerequisites: MATLAB with Simulink (R2019a).
-- To open the main model: launch MATLAB, then open the model file in Simulink (e.g., open [Sample.slx](Sample.slx)).
-- The `slprj/` folder contains generated build/simulation artifacts; these are not needed to open the model but are useful for reproducing previous runs. This repository now recommends ignoring `slprj/` (see `.gitignore`).
-- No custom S-Functions or compiled binaries were reported for this project.

Checklist items (completed/confirmed):
1. Project short description: single-phase PFC to generate 400 V DC (confirmed).
2. Canonical model: [Sample.slx](Sample.slx) (confirmed).
3. MATLAB/Simulink version: R2019a (confirmed).
4. Custom S-Functions: none (confirmed).
5. Typical simulation steps: see [README_RUN.md](README_RUN.md).
6. Authors/contact and license: none provided.
7. External datasets: none identified in repository.

Suggested README structure (final)
- Title & short description
- Status / tested with (MATLAB version, tested OS)
- Quick start (how to open/run the primary model)
- Repository layout (list of important files & folders)
- Dependencies & required toolboxes
- How to reproduce simulations / build artifacts
- Notes about `slprj/` and caches
- Contact / authors / license
- Frequently asked questions / troubleshooting

If anything above needs correction, tell me which part to change. Otherwise I have:

- Added `.gitignore` with `slprj/` to avoid committing generated artifacts.
- Added a concise run guide at [README_RUN.md](README_RUN.md) with MATLAB steps to open and simulate `Sample.slx`.

Next optional improvements I can make on request:
- Parse `Sample.slx` to list required Simulink toolboxes (best-effort without MATLAB results may be incomplete).
- Add example plots or exported simulation result files if you provide them.
