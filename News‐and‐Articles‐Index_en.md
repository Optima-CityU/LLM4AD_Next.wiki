## [LLM4AD_Next New Release | Remote Evaluation Gateway: Let Your Phone Join Algorithm Evolution](https://mp.weixin.qq.com/s/dJ6JbxhoV1kOR9nO539umg)

Even when an LLM's edited mobile graphics code compiles, two questions remain: does the image still hold up visually, and is it actually faster on the target phone? LLM4AD_Next's new **Remote Evaluation Gateway** plugs the user's own Android phone into algorithm evolution: the platform generates candidate code, while a local gateway on the PC compiles it, deploys it over ADB, and returns frames, timings, scores, diagnostics, and attachments. Using Filament v1.75.0's mobile EASU super-resolution shader, the article measures quality against a native reference with FLIP — checking both mean and worst-frame error — and measures performance with four paired, alternating original-versus-candidate runs using the median GPU time of 120 frames. Under standard or Relaxed Quality thresholds, one candidate achieved a **17.08%** overall GPU frame-time improvement on a OnePlus Ace 5 Ultimate, with both scenes' FLIP mean and worst-frame errors lower than the original; the case was also validated over USB on a Google Pixel 8. A single CLI command starts the Docker-based gateway with no phone root required. The release also covers web-initiated evolution with evaluation scripts and data kept local, plus a cloud-package Skill that helps Codex or Claude Code prepare an importable ZIP project package.

<img width="600" height="400" src="https://github.com/user-attachments/assets/a2d25d36-9d63-4f2a-8d8a-4ca1a22060ad" />

- **Published**: Dec. 21, 2026




## [AutoResearch Loop: One Machine Does the Research, Another Sits in Judgment](https://mp.weixin.qq.com/s/6-ch3zKJkRmxDCxVcelR1A)

Good research is easy to produce and hard to trust — who gets to decide whether the output is actually any good? AutoResearch Loop is our new automated-research engine on OpenLoopX, and its central move is to split "doing" from "judging" across two machines that cannot see each other. The Worker proposes ideas, writes code, runs experiments, and delivers a working artifact; the Validator holds a hidden test suite that the Worker never sees and that keeps growing as the Worker gets stronger. Each submission triggers an auditing agent that checks for cheating, reruns the existing tests from `USAGE.md`, derives new tests, and leak-checks the feedback — feedback that describes the problems without revealing any test content. Tests can only be added, never changed, metrics are decided by scripts and rubrics rather than the agent's own claims, and the task only ends when the submission budget runs out. On 11 Kaggle tasks from MLE-bench-Lite, AutoResearch Loop reaches human gold-medal level on 7 of them — a **63.6%** gold rate, the highest among 8 compared methods — and also has the best average rank (**2.82**); on the remaining 4 tasks, the closest gap to the gold line is just **0.11%**. On FrontierScience, over 17 iterative submissions the overall score rises from **29.6%** to a peak of **56.3%**. It is now freely available to try on OpenLoopX.

<img width="600" height="400" src="https://github.com/user-attachments/assets/4affecca-1eb1-45fb-a2ea-9d7e57083ea5" />

- **Published**: Nov. 20, 2026


---



## [LLM4AD_Next New Release: Automated Research + Self-Iterating AI Algorithm Evolution — LLM4AD_Next Integrates AutoResearchClaw](https://mp.weixin.qq.com/s/Tst1gqtVdrwtLId5NPWAFg)

We integrated LLM4AD_Next into **AutoResearchClaw** (arXiv:2605.20025, 14.5k stars), a popular open-source automated research system that turns a research idea into literature search, experiment design, code, analysis, and a full paper across 23 stages. But "it runs" is not "it is good enough" — auto-generated algorithms often still have clear headroom. So before the code is finalized (step 13), LLM4AD_Next iteratively evolves each core algorithm inside its `EVOLVE_START/END` region, generating multiple improved versions and verifying each with the original experiment's own evaluation: only versions that genuinely score better replace the original, otherwise everything stays as it was and the reason is recorded in `stage-13/llm4ad_comparison.json` for the paper to cite. Across two experiment families, `cma_es` improved by **49.18%** on average (fixing a mismatch where the algorithm learned from pre-clipping points but was scored on post-clipping ones), and the two ranking algorithms `ranknet_lite` and `listmle_lite` improved by **3.66%** and **0.46%** — with the evaluation programs and data untouched, so the gains can only come from the algorithms themselves.

<img width="600" height="400" src="https://github.com/user-attachments/assets/78debfda-bea2-4441-ab2e-06c233926173" />



- **Published**: Sep 21, 2026

---


## [LLM4AD_Next | Algorithm Design Skills: Packing Design Methodology into Coding Agents to Make Algorithm Design Autonomous](https://mp.weixin.qq.com/s/A_Du1SN1tLRJ3WEi6BA5_w?scene=1)

Writing code is not the same as designing algorithms: the former implements a given idea, while the latter works out from a blank slate which idea should solve the problem at all. In this article, we lift the design methodology behind EoH, FunSearch, ReEvo, MEoH, and MOEA/D out of their respective frameworks and distill each into a loadable **algorithm design Skill** — a Skill spells out what the core mechanism is, which settings it works best in, how its workflow proceeds, which pitfalls are easiest to hit, and what signals indicate healthy convergence — so a coding agent can autonomously select, combine, and execute the right approach instead of being locked into one method's run loop. Validation on TSP and Bi-TSP shows that once these methods are absorbed as agent capabilities, all three outperform their native frameworks on single-objective TSP (FunSearch improves by roughly **5.6%**), while **using only ~20 evaluations to beat native frameworks that run the full 500** — more than an order of magnitude fewer. On Bi-TSP, hypervolume improves across the board with visibly smaller standard deviation. Since evaluation is the genuinely expensive step in automatic algorithm design, this gap makes these methods highly practical under real, evaluation-budget-limited settings. We hope this leads toward an open **algorithm design Hub**, turning published methods, expert experience, and classical strategies into assets that accumulate, spread, and get reused.

<img src="https://github.com/user-attachments/assets/2a20a125-8ab1-4d2c-a9a1-fe9308edc1da" width="600" height="auto" />

- **Published**: Sep 09, 2026

---


## [LLM4AD_Next New Release: Diverse Island GA Framework — Teaching Algorithms to "Specialize" and "Review" from Memory](https://mp.weixin.qq.com/s/cs-TWWLI1WYDx9agwSbT8g)

LLM4AD_Next launches the **Diverse Island GA** framework, letting the search evolve on two axes at once. The first is "specialize": each island is kept as one of three long-lived personalities — exploitation, correction, and exploration — so that all branches don't crowd the same local optimum. The second is "review": verified successes and failures are distilled into task / project / global memory so that valuable directions don't have to be rediscovered from scratch. We ran it from scratch on nine mathematical benchmarks (circle packing, rectangle packing, hexagon packing, max/min distance ratio, uncertainty inequality, autocorrelation inequalities, minimum overlap, Heilbronn triangle, etc.), and the **algorithms our framework designs from scratch outperform the published results from Google AlphaEvolve and Baidu LoongFlow**. The article walks through two very different cases — packing 26 circles and bounding the Fourier sign-uncertainty inequality — to show how "specialize" and "review" close the loop, and reports a **~1.72%** gain when task memory is enabled under a tight 7-generation budget.

<img src="https://github.com/user-attachments/assets/6ea863c9-c432-40fc-940d-1a34b6903ad7" width="600" height="auto" />


- **Published**: Sep 7, 2026

---


## [LLM4AD_Next New Release: Memory Function Now Available, Turning Algorithm Design from "One-Shot Search" into "Continuous Accumulation"](https://mp.weixin.qq.com/s/hHD_djOtwaTR7AZr4uIlBw)

LLM4AD_Next now integrates a memory function, turning algorithm search from "one-shot search" into "continuous accumulation." This update is powered by Huawei Noah's Ark Lab's self-developed memory management platform MindMemOS — by decoupling memory from individual agents and modeling it with a unified "entity × property × time" structure, LLM4AD_Next's algorithm search process can truly persist, retrieve, and reuse historical experience. Two core changes: algorithm search now "reviews" itself — extracting "why it works" from good results and "don't do this again" from failures; project experience can be continuously accumulated — high-value conclusions are preserved in the project after user confirmation, serving the next task. The platform also offers a three-layer memory (task / project / global) to prevent experience "cross-contamination," along with two invocation modes (auto-recall and manual specification), plus full usage visualization to support reproduction, ablation, and controlled experiments.

<img src="https://github.com/user-attachments/assets/e66279ae-9b53-4e6a-ba14-c8e104e3819b" width="600" height="auto" />

- **Published**: Aug 5, 2026

---




## [LLM4AD_Next New Release: Three Top-Conference Algorithm Design Methods Integrated, Interactive Agent Upgraded](https://mp.weixin.qq.com/s/zGtrIvNoqBiqE-tGwP8PNw)

LLM4AD_Next ships two major updates. First, three of the most representative automatic algorithm design methods from recent top conferences are integrated as standard orchestrators — EoH (ICML 2024, thought+code co-evolution), ReEvo (NeurIPS 2024, evolutionary search with a reflection mechanism), and MCTS-AHD (ICML 2025, Monte Carlo Tree Search). Switch between them with a single configuration field to compare them fairly under identical problems and evaluation standards, giving researchers a trustworthy baseline. Second, the interactive agent that builds algorithm design tasks for users has been upgraded: its core is rebuilt into an autonomous, self-correcting agent that greatly improves the success rate and stability of task construction, while being injected with deep domain knowledge of platform usage and algorithm design, so it can answer your questions and proactively suggest configurations throughout the build. This article walks through both updates and offers both a web-based and a command-line way to get started.

<img src="https://github.com/user-attachments/assets/e66279ae-9b53-4e6a-ba14-c8e104e3819b" width="600" height="auto" />

- **Published**: July 23, 2026

---


## [Exploring LLM4AD_Next No.2 | Automatically Designing Combinatorial Optimization Heuristics with LLMs](https://mp.weixin.qq.com/s/gLlkIpWE1ZHo_2EBM6K8hw)

Combinatorial optimization asks: faced with discrete decision variables and an exponential search space, how can we automatically design efficient heuristic algorithms? This article shows how LLM4AD_Next tackles it with an LLM-driven evolutionary search framework — the large language model proposes candidate algorithms, an automatic evaluator scores them objectively, and the loop iterates with survival of the fittest, using an Island GA (multi-island parallel genetic algorithm) to balance exploration and exploitation. You just describe your need in one sentence of natural language, and the platform automatically generates the evaluator, algorithm skeleton, and configuration, letting you watch the algorithm evolve generation by generation. Using the TSP (Traveling Salesman Problem) and CVRP (Capacitated Vehicle Routing Problem) as examples, the article illustrates the platform's general onboarding workflow, and highlights how the same "LLM + evolutionary computation" paradigm won the 2026 CVRPLib BKS Global Challenge, while offering both a command-line and a web-based way to get started.


<img src="https://github.com/user-attachments/assets/ea0fa687-c2e2-4d43-b9b8-2eefdfc3c174" width="600" height="auto" />


- **Published**: July 13, 2026

---

## [Exploring LLM4AD_Next No.1 | Discovering Mathematical Formulas from Scientific Data](https://mp.weixin.qq.com/s/GZ-kfScXzpJZT1dE-6HIzg)

Symbolic regression tackles a deceptively simple challenge: given a set of input–output data, can we automatically find a mathematical expression that describes the underlying pattern both accurately and concisely? This article shows how LLM4AD_Next tackles it with a two-level framework — the large language model designs the structure of the expression, while numerical optimization fits the constant coefficients. You just state your needs in natural language, and the platform searches out a formula that matches your data, along with a human-readable explanation rather than a black-box result. It further walks through two real research cases — airfoil parameterization enhancement (CST-LLM) and automatic turbulence-model correction (AutoTurb) — demonstrating the method's practical potential in engineering and scientific discovery, and offers both a command-line and a web-based way to get started.

<img src="https://github.com/user-attachments/assets/e0cef40b-da31-4db6-8005-41b9fb39ee38" width="600" height="auto" />


- **Published**: July 6, 2026

---

## [LLM4AD_Next Open-Source Platform Released: "Designing Algorithms? All It Takes Is One Sentence"](https://mp.weixin.qq.com/s/3Iqb6hN06wNRXfMGwJyZiQ)

LLM4AD_Next, an open-source platform for automatic algorithm design powered by large language models, is now officially released. Designing an algorithm used to mean manual modeling, endless coding, and repeated tuning. With LLM4AD_Next, you simply describe what you need in one sentence of natural language, and the platform automatically handles the full loop of algorithm design, code generation, evaluation, and evolutionary optimization — complete with a fully visualized web interface and a built-in VSCode for editing and running on the fly. This article walks through the platform's overall positioning, core capabilities, and out-of-the-box workflow, giving you a quick sense of what "designing algorithms in one sentence" really means.

<img src="https://github.com/user-attachments/assets/e66279ae-9b53-4e6a-ba14-c8e104e3819b" width="600" height="auto" />



- **Published**: June 22, 2026

---
