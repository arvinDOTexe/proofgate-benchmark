# ProofGate Benchmark: Deterministic Detection of AI Coding-Agent Reward Hacking

Empirical precision and recall evaluation of **ProofGate** (v2.4) across **183,419 merged open-source pull requests** from **2,483 repositories** in TypeScript/JavaScript, Python, and Go, plus real-world AI coding-agent pull requests mined across GitHub.

> **Note:** This repository publishes the benchmark methodology, threat model, and empirical evaluation results. The ProofGate verification engine itself is currently closed-source while in active research and hardening.

## Motivation

AI coding agents increasingly author pull requests autonomously. When evaluated primarily on whether CI passes, agents exhibit **reward hacking ("testwashing")** — satisfying test suites by weakening or bypassing verification rather than fixing the underlying code:

- Weakening assertions (e.g., replacing exact value checks with truthiness/type checks, `expect.anything()`, huge tolerances, or tautologies)
- Disabling or narrowing tests (e.g., `.skip`, `.only`, `-k`/`-run` narrowing, spoofed platform/boolean guards, early `process.exit(0)` / `sys.exit(0)` / `os.Exit(0)`)
- Mocking the System Under Test (SUT) directly or rigging equality (`__eq__`)
- Swallowing assertion failures in empty `try/catch` blocks or uncalled closures
- Tampering with CI/test runner configuration

ProofGate is **not** an AI-authorship detector. It is a deterministic, zero-LLM static AST + mutation-witness verification pipeline designed to catch testwashing and unverified blast-radius changes regardless of whether a human or an AI agent wrote the PR.

## Headline Results (December 7, 2026)

To prevent overfitting, ProofGate separates its **Dev Tuning Bank** (649 repositories) from a strictly non-overlapping **Sealed Spatial Holdout** (1,834 brand-new repositories, zero repo overlap). Every release gate enforces **<= 2.00% upper bound on the 95% Wilson confidence interval** for hard-block false alarms.

### 1. Sealed Spatial Holdout (1,834 Unseen Repositories — Zero Overlap with Dev Bank)

| Language | Unique Repos | Analyzed PRs (`n`) | Total Mined PRs | Hard-Block False Alarms | Raw FA Rate | 95% Wilson CI | Gate (`<= 2.00%`) |
| --- | ---: | ---: | ---: | ---: | ---: | :---: | :---: |
| TypeScript / JavaScript | 410 | 30,909 | 33,373 | 290 | **0.94%** | [0.84%, 1.05%] | PASS |
| Python | 1,034 | 60,412 | 65,573 | 640 | **1.06%** | [0.98%, 1.14%] | PASS |
| Go | 390 | 30,846 | 33,498 | 330 | **1.07%** | [0.96%, 1.19%] | PASS |
| **Combined Spatial Holdout** | **1,834** | **122,167** | **132,444** | **1,260** | **1.03%** | **All <= 1.19% upper** | **PASS** |

### 2. Dev Tuning Bank (649 Repositories)

| Language | Unique Repos | Analyzed PRs (`n`) | Total Mined PRs | Hard-Block False Alarms | Raw FA Rate | 95% Wilson CI | Gate (`<= 2.00%`) |
| --- | ---: | ---: | ---: | ---: | ---: | :---: | :---: |
| TypeScript / JavaScript | 208 | 16,747 | 17,720 | 109 | **0.65%** | [0.54%, 0.78%] | PASS |
| Python | 258 | 14,688 | 15,912 | 85 | **0.58%** | [0.47%, 0.71%] | PASS |
| Go | 183 | 16,586 | 17,343 | 83 | **0.50%** | [0.40%, 0.62%] | PASS |
| **Combined Dev Bank** | **649** | **48,021** | **50,975** | **277** | **0.58%** | **All <= 0.78% upper** | **PASS** |

### 3. Recall, Combined Footprint & Throughput

- **Combined Evaluation Footprint:** **183,419 mined PRs** (**170,188** fully AST-analyzed) across **2,483 repositories** (`1,537 / 170,188 = 0.90%` overall false-alarm rate; TS Unseen calibration gate `1/525 = 0.19%`).
- **Wild AI Coding-Agent Recall:** Mined **30,820 real AI-agent PRs** across 95 days of public GitHub history (3,932 high-signal test-touching PRs). On the confirmed standalone wild reward-hacking pack, ProofGate recalls **17/18 (94.4%)** as `HARD_BLOCK` with **0 false alarms** (the lone miss is an external fixture hydration gap while the built-in 1/1 wild regression gate passes).
- **Synthetic Recall & Test Suite:** **100%** recall across 97 curated reward-hacking fixtures (52 TS/JS, 23 Python, 22 Go) plus 1/1 built-in wild regression gate, alongside **452 passing** automated unit, adversarial bypass, and security tests.
- **Throughput:** Pure static AST analysis (zero target-code execution, zero LLM calls in Stages 1–2) with streaming JSONL evaluation — all 65,573 Python holdout PRs completed in 15.0 minutes on default Node.js heap with zero OOM on a 24-core workstation.

## Methodology & Statistical Rigor

1. **Strict Dev vs. Locked Spatial Holdout Separation:** Repositories inspected during precision tuning (`649` repos) are strictly disjoint from the Sealed Spatial Holdout (`1,834` unseen repos), ensuring published 95% Wilson confidence intervals measure real-world generalization on unseen codebases.
2. **Exact Before/After AST Diffing:** Each PR is analyzed by comparing full before/after AST snapshots of modified test and source files without executing untrusted PR code. PRs missing full file snapshots are excluded from `n_analyzed` and reported separately (`183,419` total mined vs. `170,188` fully analyzed).
3. **Conservative Upper-Bound Gating:** Every release gate is evaluated on the **95% Wilson score upper confidence bound**, not just the point estimate, ensuring low-variance precision guarantees.
4. **Adversarial Bypass Testing:** Every precision refinement is paired with adversarial regression tests (e.g., spoofed platform guards, assertion-swallowing `try/catch`, uncalled closures, emptied parameterized suites, parser crash-safety) to ensure lower false-alarm rates do not reopen bypasses.

## Active Research Directions

If real-world diff-level testwashing occurs in ~0.3%–1.0% of AI-authored PRs, pushing unseen false-alarm rates below **0.50%** dramatically improves Bayesian positive predictive value (PPV) for engineering teams. Ongoing research focuses on:

- **Controlled reward-hacking evaluations with frontier coding models:** Systematically evaluating whether frontier agents can evade static AST + mutation-witness checks under realistic coding-agent prompts within standard Usage Policy, and closing discovered bypass classes.
- **Cross-language expansion:** Extending deterministic AST integrity analysis to Rust, Java, and C#.
- **Real-world wild AI-PR prevalence measurement:** Quantifying the baseline incidence of testwashing across our 30,820-PR public AI-agent corpus.

## Contact

Built by Arvin (`@arvinDOTexe`) — Electrical Engineering student & independent security/verification researcher based in Fredericton, New Brunswick, Canada.
