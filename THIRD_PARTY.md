# Third-Party Attributions

Every borrowed implementation, serving recipe, or design idea adapted from public Kaggle notebooks or external repositories is recorded here.

| Source / Notebook | Author | What was studied / adapted | Licence / Notes |
| :--- | :--- | :--- | :--- |
| `gga-agent-0-429.ipynb` (Turn Mode v2 + Controller Trial/Lead + Fast Cache & Grid) | `kindasomethin`, `ozertuu`, `areebbb`, `evgendvorkin`, `kozykappa`, `lightningv08`, `dennis6886`, `dosjannazirbayev` | Audited for SGLang + SM120 cache startup, off-by-one input attribution, game-area crop, and stale-coach guard | Audit only; hardcoded sample solvers excluded |
| `GGA: QwenFN agent` | `nihilisticneuralnet` | Planner/actor structure and `GGAInferenceServer` submission flow | Referenced inside `gga-agent-0-429.ipynb` |
| `GGA Public Solver` (`gga-public-solver.ipynb`) | `huikang` (Tong Hui Kang), `kindasomethin` | Qwen4-35B-A3B-FP8 SGLang serving flags, image prefix-cache patch, change-image/probe-gate ideas (scripted solvers excluded) | Excluded from hidden-game pipeline |
| `gga-0-387-when-should-an-agent-ignore-its-coach.ipynb` | Community author (builds on `kindasomethin` `0.399`) | Stale-coach screen-matching guard and 3-window freeze detection for stall recovery | Audit only; hardcoded sample solvers excluded |
